# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_isp_params.c

## Purpose
This generated implementation is the host-side bridge from `struct ia_css_isp_parameters` to the per-binary ISP memory parameter blocks. It encodes CSS configuration into DMEM, VMEM, VAMEM, and HMEM regions using offsets stored in the selected `ia_css_binary`.

## Important APIs/Data Structures
The exported dispatch table is `ia_css_kernel_process_param[IA_CSS_NUM_PARAMETER_IDS]`. Public setters and aggregators include many `ia_css_set_*_config()` functions plus `ia_css_get_configs()` and `ia_css_set_configs()`. The key inputs are `struct ia_css_pipeline_stage`, `stage->binary->info->mem_offsets.offsets.param`, `stage->binary->mem_params.params`, and `struct ia_css_isp_parameters` change flags.

## Control Flow
Each static `ia_css_process_*()` function reads a generated size/offset entry, skips zero-sized blocks, casts the target memory address to the kernel-specific parameter struct, calls a kernel encoder when needed, then marks `isp_params_changed` and `isp_mem_params_changed[pipe_id][stage_num][mem]`. The dispatch table order must match `enum ia_css_parameter_ids`. Setters copy caller configs into the aggregate parameter object and set the corresponding `config_changed[]` bit; several related SDIS setters mark all coefficient/projection IDs together.

## Dependencies
This file includes nearly every ISP kernel host encoder used by atomisp, including AA, ANR, BH, BNR, CNR, crop, CSC, CTC, DE, DP, FPN, GC, MACC, OB, output, S3A, SDIS, TNR, WB, XNR, YNR, BNLM, and conversion helpers. It also depends on `ia_css_pipeline.h`, `ia_css_isp_params.h`, `ia_css_debug.h`, and `assert_support.h`.

## Integration Points
`sh_css_param_update_isp_params()` and pipe/stream configuration paths use the dispatch table to refresh binary memory before committing parameters to firmware. The setters are fed by `ia_css_pipe_set_isp_config()` and stream-level ISP config APIs.

## Risks
The code trusts generated offsets and sizes to match the binary layout; enum/table drift writes the wrong memory block. Many casts are raw byte-address casts into memory parameter arrays, so alignment and size bugs are dangerous. Some setters deliberately map one public config to multiple parameter IDs, which can cause stale firmware state if future generated IDs are added without matching change flags.

## Test/Build Signals
Build coverage requires all included kernel headers and encoder prototypes to match. Runtime signals are debug traces, changed memory masks, and successful ISP parameter application in preview, video, capture, and YUVPP streams.
