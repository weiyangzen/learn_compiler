# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.h

## Purpose
`dpu_hw_dsc.h` declares the DPU DSC hardware abstraction and topology mode flags. It provides the common ops interface used by both legacy/basic and v1.2 DSC implementations.

## Important APIs/Data Structures
Mode flags are `DSC_MODE_SPLIT_PANEL`, `DSC_MODE_MULTIPLEX`, and `DSC_MODE_VIDEO`. `struct dpu_hw_dsc_ops` exposes disable, encoder config, threshold config, and pingpong bind functions. `struct dpu_hw_dsc` stores register mapping, DSC id, catalog caps, and ops. Constructors are `dpu_hw_dsc_init()` and `dpu_hw_dsc_init_1_2()`.

## Control Flow
The header has no runtime flow beyond `to_dpu_hw_dsc()`. Callers select an initializer appropriate to hardware/catalog revision and then call ops after clocks are enabled.

## Dependencies
It depends on DRM DSC configuration definitions and DPU catalog types, including DSC ids, pingpong ids, and `struct dpu_dsc_cfg`.

## Integration Points
Encoders and resource managers use the abstraction to program DSC blocks, bind them into pingpong/output topology, and coordinate CTL flushes. INTF and timing code consume DSC enable state but not this header directly in all paths.

## Risks
Ops may be NULL depending on initializer or hardware support, particularly pingpong binding. Callers must provide a fully populated and validated `drm_dsc_config`; the API does not validate every DSC field.

## Test/Build Signals
Compilation verifies both DSC implementation files agree with the shared ops type. Runtime signals include DSC init success, valid compressed modes, and no NULL callback use for unsupported operations.
