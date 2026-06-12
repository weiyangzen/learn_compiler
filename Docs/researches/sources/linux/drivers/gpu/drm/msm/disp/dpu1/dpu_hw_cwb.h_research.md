# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cwb.h

## Purpose
`dpu_hw_cwb.h` declares the concurrent writeback mux hardware abstraction. It defines the configuration used to select a source pingpong and tap point for CWB capture.

## Important APIs/Data Structures
`enum cwb_mode_input` defines supported tap points: layer mixer output and DSPP output. `struct dpu_hw_cwb_setup_cfg` contains `pp_idx` and `input`. `struct dpu_hw_cwb_ops` exposes `config_cwb()`. `struct dpu_hw_cwb` stores register mapping, CWB id, and ops. `dpu_hw_cwb_init()` constructs the wrapper, and `to_dpu_hw_cwb()` converts from the common hardware block base.

## Control Flow
The header has only declarations and the container conversion helper. The implementation handles validation and register writes.

## Dependencies
It depends on `dpu_hw_util.h` for register and hardware block types and on catalog `struct dpu_cwb_cfg` plus DPU pingpong/CWB enums from the broader DPU headers.

## Integration Points
CWB is used by writeback helper code to mirror or capture real-time output. It connects to CTL CWB active/flush programming and to writeback encoder setup paths.

## Risks
The API exposes a minimal config without explicit enable/disable flags; disable is represented indirectly by pingpong selection in the implementation. Callers must understand valid input modes and pingpong ids.

## Test/Build Signals
Compilation validates CWB object users. Runtime signals include CWB init for catalogs with CWB entries and correct concurrent writeback output from LM or DSPP tap points.
