# 🔥 CR-10S Pro V2 Klipper Config 2026 — Fixed, Mainsail/Fluidd Ready

A cleaned-up, bug-fixed **Klipper `printer.cfg`** for the **Creality CR-10S Pro V2** (stock ATmega2560 board + BLTouch). Drop it in, set your serial ID, calibrate, print.

## ✅ What's fixed vs. the common config floating around

| Problem | Fix |
|---|---|
| `[bed_screws]` screw4 duplicated screw1 (`13,38`) | Corrected to rear-left `13,278` |
| Filament runout called undefined `PAUSE_PARK` → "Unknown command" | Uses `pause_on_runout: True` (real `PAUSE`) |
| No web UI sections | Added `[virtual_sdcard]`, `[display_status]`, `[exclude_object]`, `[idle_timeout]` |
| No pause/resume/cancel handling | Added `PAUSE` / `RESUME` / `CANCEL_PRINT` macros (retract, Z-lift, park) |
| Unclear what to calibrate | Inline notes on every value you must tune |

## 🚀 Quick start

1. Flash Klipper for **atmega2560**.
2. Copy `printer.cfg` to `~/printer_data/config/`.
3. Set your MCU: `ls /dev/serial/by-id/` → paste into `[mcu] serial:`.
4. Run the calibrations below.

## 🎯 Calibrate before first print

```
PROBE_CALIBRATE                              # z_offset (placeholder is 2!)
PID_CALIBRATE HEATER=extruder TARGET=210
PID_CALIBRATE HEATER=heater_bed TARGET=60
SCREWS_TILT_CALCULATE                        # bed leveling with BLTouch
SAVE_CONFIG
```

- **Extruder direction:** extrude a little first. If filament goes backwards, change `dir_pin: PA6` → `!PA6`.
- **E-steps:** `rotation_distance: 22.9` matches the stock extruder (~140 steps/mm). Verify with a 100 mm extrude test.
- **Bed screws:** if yours are M4, set `screw_thread: CW-M4`.
- **Clone BLTouch?** If probing fails, set `stow_on_each_sample: True` and `probe_with_touch_mode: False`.

## ⚠️ Notes

- Using KIAUH's `mainsail.cfg` / `fluidd.cfg` include? Delete the `[virtual_sdcard]`, `[display_status]`, `[pause_resume]` sections and the MACROS block, or Klipper will say *"Section already exists"*.
- The stock DWIN touchscreen does **not** work with Klipper — control via Mainsail/Fluidd.
- Pins are for the **stock CR-10S Pro V2 board only**. Different board (SKR, Creality 4.2.x…) = different pins.

## 📜 License

MIT — use it, fork it, print with it. Based on the official Klipper example config.

---
Made by [tbrkcode](https://github.com/tbrkcode) · 2026
