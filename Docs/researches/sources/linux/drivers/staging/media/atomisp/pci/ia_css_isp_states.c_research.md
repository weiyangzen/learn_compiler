# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_isp_states.c

## Purpose
This generated implementation initializes ISP state-memory blocks for kernels that maintain persistent DMEM or VMEM state across frames.

## Important APIs/Data Structures
The exported API is `ia_css_kernel_init_state[IA_CSS_NUM_STATE_IDS]`. Each initializer receives `const struct ia_css_binary *binary` and uses `binary->info->mem_offsets.offsets.state` plus `binary->mem_params.params[IA_CSS_PARAM_CLASS_STATE]`.

## Control Flow
Each static `ia_css_initialize_*_state()` reads a state block size and offset. If the block exists, it either zeroes the target memory with `memset()` or calls a kernel-specific state initializer such as `ia_css_init_cnr_state()`, `ia_css_init_dp_state()`, `ia_css_init_tnr_state()`, or `ia_css_init_ref_state()`. The function pointer table maps state IDs to initializers.

## Dependencies
The file depends on `ia_css_pipeline.h`, `ia_css_isp_states.h`, `ia_css_debug.h`, and `assert_support.h`. Kernel state helpers are included transitively through `ia_css_isp_states.h`.

## Integration Points
Pipeline creation and binary setup call this table before a binary starts processing frames. It prepares state memory that later parameter processing and firmware execution assume is valid.

## Risks
The table order must stay synchronized with `enum ia_css_state_ids`. Zeroing AA state while calling custom initializers for other kernels means newly added state blocks need explicit treatment if simple zeroing is insufficient.

## Test/Build Signals
Build signals include successful linkage of every `ia_css_init_*_state()` helper. Runtime issues would appear as unstable first frames, bad temporal filtering, or stateful ISP kernels behaving differently after stream restart.
