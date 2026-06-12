# Research: sources/linux/drivers/media/platform/qcom/venus/venc.h

## Purpose
This header is the small local interface between the Venus encoder implementation and its control setup file. It forward-declares `struct venus_inst` and exports `venc_ctrl_init()` for use by `venc.c`.

## Important APIs/data structures
The only public API is `int venc_ctrl_init(struct venus_inst *inst);`. The guarded forward declaration keeps the header independent from the full Venus core definitions while still allowing the control initializer to be called from the encoder open path.

## Control flow
`venc.c` includes this header and calls `venc_ctrl_init()` after allocating a per-file `venus_inst`. `venc_ctrls.c` includes the same header to provide the function definition. There is no runtime logic in the header itself.

## Dependencies
The header has no external includes and depends only on the local include guard `__VENUS_VENC_H__`. Its forward declaration expects the including C files to include full Venus definitions where member access is needed.

## Integration points
This file forms the narrow compile-time contract between encoder session setup and V4L2 control registration. Keeping only the control initializer visible prevents `venc_ctrls.c` internals from leaking into other Venus modules.

## Risks
The main risk is interface drift: if `venc_ctrl_init()` changes signature in `venc_ctrls.c` but this declaration is not updated, the encoder will fail to build. Because the header intentionally hides `struct venus_inst`, it cannot validate struct layout or ownership assumptions.

## Test/build signals
Successful compilation of `venc.c` and `venc_ctrls.c` is the relevant signal. A missing or mismatched declaration would surface as compiler diagnostics around `venc_ctrl_init()`.
