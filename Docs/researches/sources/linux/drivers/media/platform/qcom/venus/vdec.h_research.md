# Research: sources/linux/drivers/media/platform/qcom/venus/vdec.h

## Purpose
`vdec.h` exposes the decoder-control initialization entry point used by the decoder instance setup code. It is a narrow header connecting `vdec.c` to `vdec_ctrls.c`.

## Important APIs/Data Structures
The header forward-declares use of `struct venus_inst` through its function prototype and declares `int vdec_ctrl_init(struct venus_inst *inst)`.

## Control Flow
There is no implementation in the header. `vdec_open()` calls `vdec_ctrl_init()` after allocating and partially initializing a decoder instance and before finalizing mem2mem/HFI session setup.

## Dependencies
The header depends on includers having the Venus instance type available. The implementation depends on V4L2 control APIs and decoder control state in `struct venus_inst`.

## Integration Points
`vdec.c` includes this header to install per-instance controls during open. `vdec_ctrls.c` implements the function and stores control values under `inst->controls.dec`, which `vdec_set_properties()` later translates to HFI properties.

## Risks
The header deliberately exposes only one function; any decoder-control lifecycle changes must keep open/error unwind paths in sync. If `vdec_ctrl_init()` fails, `vdec_open()` must free the instance before any HFI session is created.

## Test/Build Signals
Compilation validates the prototype between `vdec.c` and `vdec_ctrls.c`. Runtime signals include successful decoder open with a populated V4L2 control handler, and correct teardown when control initialization fails.
