# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.h

## Purpose
Declares the legacy MDP VPU state object and IPI helper APIs.

## Important APIs/Data Structures
`struct mtk_mdp_vpu` stores the VPU platform device, firmware instance address, last failure status, and mapped `struct mdp_process_vsi` pointer. APIs register the IPI handler, initialize/deinitialize firmware context, and process a frame.

## Control Flow
No executable flow exists. The lifecycle encoded by this header is register once, init per context, process per job, deinit at release.

## Dependencies
Includes `mtk_mdp_ipi.h` for the firmware ABI.

## Integration Points
Embedded in `struct mtk_mdp_ctx` and used by mem2mem worker and context lifecycle paths.

## Risks
The `vsi` pointer is valid only after a successful init ack. Users must not populate process data before init.

## Test/Build Signals
Compile with VPU implementation and mem2mem code. Runtime tests should ensure streamon performs init before any process call.
