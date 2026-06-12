# Research: sources/linux/include/linux/pinctrl/pinctrl-state.h

## Purpose
Provides standard string names for common pinctrl states used by device drivers and power-management paths.

## Important APIs/Data Structures
Defines `PINCTRL_STATE_DEFAULT`, `PINCTRL_STATE_INIT`, `PINCTRL_STATE_IDLE`, and `PINCTRL_STATE_SLEEP`.

## Control Flow
Drivers and core setup code look up these named states and select them at probe, post-probe, runtime idle/suspend, runtime resume, system suspend, and system resume boundaries.

## Dependencies
No external includes or types are required.

## Integration Points
The strings are shared with firmware descriptions and driver calls to pinctrl state lookup/selection APIs outside this header.

## Risks
The API is string-based, so typos or mismatches in firmware nodes prevent state selection. `init` has special sequencing expectations: pins may be moved to `default` after probe if still in `init`.

## Test/Build Signals
Build signals are minimal because this is macro-only. Runtime signals are probe and suspend/resume logs that indicate missing pinctrl states or failed state selection.
