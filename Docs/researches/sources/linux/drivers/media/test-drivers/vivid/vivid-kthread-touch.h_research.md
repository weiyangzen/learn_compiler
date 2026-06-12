# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-kthread-touch.h

## Purpose
`vivid-kthread-touch.h` exposes the touch capture thread lifecycle API.

## Important APIs/Data Structures
It declares `vivid_start_generating_touch_cap(struct vivid_dev *dev)` and `vivid_stop_generating_touch_cap(struct vivid_dev *dev)`. These operate on touch streaming state stored in `struct vivid_dev`.

## Control Flow
Touch capture queue start calls the start function; queue stop calls the stop function. The implementation owns creation and shutdown of the touch kthread.

## Dependencies
The header assumes `struct vivid_dev` is already declared by includers. Its include guard is named `_VIVID_KTHREAD_CAP_H_`, the same style as the capture kthread header, which may be accidental.

## Integration Points
Included by `vivid-kthread-touch.c` and `vivid-touch-cap.c`.

## Risks
The duplicate-looking include guard name can collide if this header is included in the same translation unit after `vivid-kthread-cap.h`, hiding these declarations. Current listed files do not include both together, but the guard naming is fragile.

## Test/Build Signals
Build failures would appear as missing touch start/stop prototypes if include order changes. Runtime validation is touch capture stream start/stop behavior.
