# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c

## Purpose
This file implements a MIPI DSI DRM panel driver for Samsung S6E3HA2 and S6E3HF2 AMOLED panels. It includes variant-specific modes, extensive vendor setup, gamma-table brightness control, VINT updates, and regulator/GPIO power sequencing.

## Important APIs/Data Structures
`struct s6e3ha2` stores device, panel, backlight, two regulators, reset/enable GPIOs, and selected descriptor. `struct s6e3ha2_panel_desc` maps compatibles to a mode and HA2/HF2 type. `gamma_tbl` and `vint_table` feed brightness calculations. `s6e3ha2_drm_funcs` wires the panel callbacks, and `s6e3ha2_bl_ops` exposes a 0-100 backlight scale.

## Control Flow
Probe selects descriptor data, configures four-lane RGB888 DSI with noncontinuous clock and no-HFP/HBP/HSA/EOT flags, gets `vdd3` and `vci`, gets reset and enable GPIOs, registers backlight, adds the panel, and attaches. `prepare()` powers on supplies and GPIOs, exits sleep, unlocks command keys, and performs single-DSI/frequency calibration. `enable()` enables TE, programs touch hsync, pentile, POC, PCD, error, brightness/gamma/AOR/ELVSS/ACL/HBM settings, turns display on, and marks backlight power on. `disable()` enters sleep, turns display off, waits, and marks backlight reduced.

## Dependencies
The driver uses DRM MIPI DSI, DRM panel/modes, regulator bulk APIs, GPIO descriptors, and Linux backlight.

## Integration Points
It binds to `samsung,s6e3ha2` and `samsung,s6e3hf2`, selecting 1440x2560 or 1600x2560 mode respectively. `prepare_prev_first` is set for bridge ordering.

## Risks
Brightness updates send gamma tables and VINT under command keys; invalid backlight state returns `-EPERM`. The disable order sends sleep-in before display-off, which is unusual and should be treated as intentional only if hardware-proven. Manual backlight registration is not devm-managed and must be unregistered on failures/removal.

## Test/Build Signals
Build with DRM_MIPI_DSI and BACKLIGHT. Runtime checks include both compatible modes, successful backlight registration/unregistration, gamma index mapping at 0/80/100 brightness, and DSI errors from every `s6e3ha2_call_write_func()` path.
