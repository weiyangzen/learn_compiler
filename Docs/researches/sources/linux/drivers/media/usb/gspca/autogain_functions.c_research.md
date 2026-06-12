# Research: sources/linux/drivers/media/usb/gspca/autogain_functions.c

## Purpose
`autogain_functions.c` provides shared automatic gain/exposure algorithms for GSPCA subdrivers. It adjusts V4L2 gain and exposure controls based on measured average luminance and a desired target, with separate logic for fine-grained and coarse-grained exposure hardware.

## Important APIs/Data Structures
- `gspca_expo_autogain()` implements a knee-style gain/exposure algorithm and is exported.
- `gspca_coarse_grained_expo_autogain()` implements a steadier algorithm for cameras where exposure steps are large and is exported.
- Both functions operate on `struct gspca_dev` fields: `autogain`, `gain`, `exposure`, `exp_too_low_cnt`, and `exp_too_high_cnt`.
- V4L2 control getters/setters are the only mechanism for applying changes.

## Control Flow
Both helpers first return without change if autogain is disabled. The fine-grained helper computes a step count from luminance error and deadzone, then repeatedly adjusts gain or exposure according to the knee thresholds and control limits. The coarse-grained helper computes preferred gain bounds at 40 percent and 80 percent of the gain range, adjusts gain first, increments exposure-too-high/low counters when gain saturates outside that band, and changes exposure only after repeated out-of-range frames. Both helpers set changed controls and return `1` when a gain or exposure value was changed.

## Dependencies
- `gspca.h` for `struct gspca_dev`, debug helpers, and control pointers.
- V4L2 control APIs through the GSPCA header.
- Subdrivers must provide meaningful gain, exposure, and autogain controls before calling these helpers.

## Integration Points
The Makefile links this file into `gspca_main.o`, making the exported helpers available to GSPCA subdriver modules. Subdrivers can call these functions from frame-processing or dequeue callbacks after computing average luminance.

## Risks
- The helpers assume `gspca_dev->autogain`, `gain`, and `exposure` are valid controls; missing controls would lead to invalid dereferences.
- Deadzone values must be nonzero; callers passing zero would trigger division by zero.
- Control updates can oscillate if caller-provided luminance is noisy or if gain/exposure ranges do not match the hardware behavior.
- The coarse algorithm relies on persistent counters in `struct gspca_dev`; callers should not reset them unexpectedly between frames.

## Test/Build Signals
- Build should confirm both helpers are exported from `gspca_main`.
- Unit-style validation can simulate luminance above/below target and verify expected gain/exposure transitions.
- Runtime signals are debug lines under `D_FRAM` showing luminance, step counts, and changed gain/exposure values.
