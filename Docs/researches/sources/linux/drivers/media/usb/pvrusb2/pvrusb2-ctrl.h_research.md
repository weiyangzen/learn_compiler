# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-ctrl.h

## Purpose
Declares the PVRUSB2 control API used by the driver's V4L2, sysfs, and debug-facing layers.

## Important APIs/Data Structures
- Forward declares `struct pvr2_ctrl`.
- Defines `enum pvr2_ctl_type` for int, enum, bitmask, and bool controls.
- Declares typed setters/getters, metadata accessors, V4L ID/flag helpers, writability/custom-symbol checks, and symbol conversion functions.

## Control Flow
No executable control flow. The declarations describe the call surface implemented in `pvrusb2-ctrl.c`.

## Dependencies
This header is intentionally light and does not include heavyweight internals, reducing coupling for consumers.

## Integration Points
Included wherever PVRUSB2 control handles need to be inspected or manipulated, especially user-interface layers.

## Risks
The API exposes raw `int` masks/values and caller-provided buffers, so correctness depends on implementation-side validation and caller buffer sizes. Enum values must remain aligned with control descriptor expectations.

## Test/Build Signals
Compiler checks should catch signature drift. Runtime tests should validate that all declared helpers behave consistently across concrete control descriptors.
