# Research: sources/linux/sound/drivers/pcsp/pcsp_input.h

## Purpose
This header declares the PC speaker input-beep helper interface used by the main PCSP platform driver.

## Important APIs/data structures
- `pcspkr_input_init(struct input_dev **rdev, struct device *dev)` creates and registers the input device.
- `pcspkr_stop_sound(void)` stops any active PIT-driven beep.
- The include guard is `__PCSP_INPUT_H__`.

## Control flow
The header has no runtime control flow. It provides declarations so `pcsp.c` can call into `pcsp_input.c`.

## Dependencies
The prototypes reference `struct input_dev` and `struct device`; callers include the appropriate Linux headers before or alongside this header.

## Integration points
It connects `pcsp.c` to the input-device implementation in `pcsp_input.c`. It is local to the PCSP driver directory.

## Risks
The interface is intentionally small; any new input behavior requires changing both this header and the implementation. The header does not include forward declarations itself, so include ordering matters if used from a new file.

## Test/build signals
Build signals include successful prototype matching and no missing declarations for `pcspkr_input_init()` or `pcspkr_stop_sound()` in `pcsp.c`.
