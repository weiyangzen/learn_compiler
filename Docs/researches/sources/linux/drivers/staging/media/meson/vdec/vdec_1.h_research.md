# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_1.h

## Purpose
This header exposes the VDEC_1 engine operations table to Meson VDEC platform format data.

## Important APIs/Data Structures
- Include guard `__MESON_VDEC_VDEC_1_H_` prevents duplicate inclusion.
- It includes `vdec.h` for `struct amvdec_ops`.
- `extern struct amvdec_ops vdec_1_ops;` declares the VDEC_1 backend implemented in `vdec_1.c`.

## Control Flow
The header has no runtime logic. It allows platform/format code to reference VDEC_1 engine callbacks.

## Dependencies
It depends on `vdec.h` and on `vdec_1.o` being linked into the `meson-vdec` aggregate.

## Integration Points
Platform format entries for codecs handled by VDEC_1 can set `.vdec_ops = &vdec_1_ops`, after which the generic core calls start/stop/parser/FIFO callbacks through the session format.

## Risks
Only the ops table is exported, keeping implementation private. Declaration/object-list drift would cause link errors or missing VDEC_1 support.

## Test/Build Signals
A successful `meson-vdec` link with formats referencing VDEC_1 validates this header. Runtime decode on VDEC_1-backed formats validates the operation table.
