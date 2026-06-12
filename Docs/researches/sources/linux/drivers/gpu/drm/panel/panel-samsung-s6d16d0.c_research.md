# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6d16d0.c

## Purpose
This file implements a command-mode MIPI DSI panel driver for the Samsung S6D16D0 864x480 AMOLED panel. It uses fixed timings mostly as a DRM mode placeholder because the panel is command-driven.

## Important APIs/Data Structures
`struct s6d16d0` stores the owning device, DRM panel, `vdd1` regulator, and optional reset GPIO. `samsung_s6d16d0_mode` defines the single advertised mode. `s6d16d0_drm_funcs` implements the full panel lifecycle: disable, unprepare, prepare, enable, and get_modes.

## Control Flow
Probe allocates the panel, configures a two-lane RGB888 DSI endpoint with explicit HS/LP rates and non-continuous clocking, gets supply and reset GPIO, adds the panel, and attaches to DSI. `prepare()` enables power, pulses reset, waits 120 ms, enables TE at vblank, and exits sleep. `enable()` sends display-on. `disable()` sends display-off. `unprepare()` enters sleep, asserts reset, and disables the supply.

## Dependencies
The driver uses DRM MIPI DSI helpers, DRM panel/mode helpers, regulator and GPIO consumer APIs, and DCS TE/sleep/display commands.

## Integration Points
It binds to `samsung,s6d16d0` and registers as `panel-samsung-s6d16d0`. It does not set `MIPI_DSI_MODE_VIDEO`; the DSI host must support command-only operation with the provided link rates.

## Risks
The prepare error path does not disable the supply after TE or sleep-out failures. The fixed mode is described as not very useful for command mode, so consumers must not infer a conventional video stream from it. Optional reset may hide hardware wiring issues until runtime.

## Test/Build Signals
Build with DRM_MIPI_DSI enabled. Runtime signals include DSI attach success, a single 864x480 preferred mode, valid TE enable and sleep-out transactions, and correct handling of command-mode transfer with `hs_rate` 420160000 and `lp_rate` 19200000.
