# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cwb.c

## Purpose
`dpu_hw_cwb.c` implements the concurrent writeback mux wrapper. It programs which real-time pingpong output feeds a CWB path and selects the CWB input tap point.

## Important APIs/Data Structures
The exported API is `dpu_hw_cwb_init()`, returning `struct dpu_hw_cwb` with `ops.config_cwb`. `dpu_hw_cwb_config()` consumes `struct dpu_hw_cwb_setup_cfg`, using `pp_idx` and `input` to write `CWB_MUX` and `CWB_MODE`.

## Control Flow
Initialization validates the mapped address, allocates the hardware object, sets the register base from catalog base offset, assigns the debug mask and id, and installs `config_cwb`. Configuration returns early for NULL config or invalid input mode, computes a disabled mux value of `0xf` by default, maps valid pingpong ids to mux bits, encodes the input mode, and writes both registers.

## Dependencies
The file depends on DRM managed allocation, Linux bitfield helpers, DPU register utilities through the header, and catalog `dpu_cwb_cfg` data.

## Integration Points
Encoder helpers can configure CWB when writeback captures from a live display path. CTL has CWB active and flush registers, while writeback encoder setup calls the helper layer that eventually uses this hardware op.

## Risks
The function silently returns on invalid input mode or NULL config, so caller diagnostics may be limited. Pingpong validation only checks `PINGPONG_NONE` and `< PINGPONG_MAX`; incorrect but in-range ids can still route the wrong source. The default disabled mux value must match hardware.

## Test/Build Signals
Build validates CWB types and register helper usage. Runtime signals include successful concurrent writeback capture, expected CWB mux register values in debug dumps, and no CWB flush/topology errors during writeback setup.
