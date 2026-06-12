# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css-params.c

## Purpose

`ipu3-css-params.c` builds the firmware parameter payloads that the IPU3 CSS pipeline consumes while streaming. It translates V4L2/CSS pipe geometry, firmware binary capabilities, and optional `ipu3_uapi_params` user controls into ABI structures for accelerator clusters, output-system scaling/formatting, late-bound VMEM/DMEM parameter memories, optical black grids, and GDC warp tables.

The file is computational rather than device-register oriented: it performs scaler math, stripe partitioning, statistics-grid splitting, default parameter generation, and old/new parameter merging before `ipu3-css.c` queues the resulting DMA-backed parameter buffers to firmware.

## Important APIs/Data Structures

- `imgu_css_cfg_acc()` is the main public accelerator parameter builder. It fills `struct imgu_abi_acc_param` from user-selected fields, previous parameters, or defaults from `ipu3-tables.h`.
- `imgu_css_cfg_vmem0()` and `imgu_css_cfg_dmem0()` fill late-binding ISP parameter memory blocks for linearization, TNR3, and XNR3 using firmware memory offsets.
- `imgu_css_cfg_gdc_table()` generates a unity GDC morphing table for luma/chroma block mappings.
- `struct imgu_css_scaler_info` stores OSYS scaler phase step, exponent shift, phase initialization, padding, and crop values.
- `struct imgu_css_frame_params` and `struct imgu_css_stripe_params` are local staging structures that describe per-pin output formatter state and per-stripe scaler/formatter dimensions.
- `struct process_lines` abstracts AF/AWB/AWB_FR intra-frame operation-list generation.

## Control Flow

The parameter path starts in `imgu_css_set_parameters()` in `ipu3-css.c`, which gets fresh pool entries and calls the public builders in this file. `imgu_css_cfg_acc()` first calls `imgu_css_cfg_acc_stripe()`, which in turn calls `imgu_css_osys_calc()` and the scaler/stripe helpers to populate output-system and stripe metadata. It then configures the input feeder, BNR, demosaic, CCM, gamma, CSC, CDS, shading, DVS stats, YUV processing blocks, BDS, ANR, AWB_FR, AE, AF, and AWB.

OSYS setup flows through `imgu_css_scaler_setup_lut()`, `imgu_css_scaler_calc()`, `imgu_css_osys_calc_frame_and_stripe_params()`, and `imgu_css_osys_calc()`. These functions calculate luma/chroma scaler coefficient tables, phase state, output dimensions, per-stripe offsets, block sizes, padding, cropping, and formatter FIFO/buffer parameters. Multi-stripe handling includes alignment and chroma/luma synchronization workarounds.

Statistics-grid control flows through `imgu_css_shd_ops_calc()` for shading and `imgu_css_acc_process_lines()` for AF/AWB/AWB_FR. These produce firmware operation lists containing transfer and process-lines commands based on grid dimensions, slice height, image height, and accelerator enablement.

VMEM/DMEM configuration uses `imgu_css_cfg_copy()` to locate the target parameter structure inside a binary parameter memory blob. The helper copies user data, copies the prior value, or returns the target location for default generation.

## Dependencies

This file depends on `ipu3-css.h` for pipe, queue, and rectangle state; `ipu3-css-fw.h` for firmware ABI memory-offset lookup; `ipu3-tables.h` for defaults and scaler/BDS tables; and `ipu3-css-params.h` for its exported declarations. It uses many ABI and UAPI structures from headers included transitively through those files.

The functions assume that `css->pipes[pipe]` has already been format-validated, that the selected firmware binary index is valid, and that binary parameter memory blobs are already DMA allocated by the CSS core.

## Integration Points

`ipu3-css.c` is the direct caller for all exported functions here. The resulting `acc`, `vmem0`, `dmem0`, `gdc`, and obgrid buffers are attached to `struct imgu_abi_parameter_set_info` and queued to firmware queue A. The OSYS and stripe fields generated here must agree with firmware iterator/stage setup built in `imgu_css_pipeline_init()`.

The generated GDC table integrates with DVS/GDC auxiliary reference frames allocated by the CSS core. Grid/statistics parameters integrate with userspace metadata formats declared by the IPU3 UAPI.

## Risks

The file contains dense fixed-point and alignment math, so off-by-one errors can create invalid firmware programming, output corruption, or hangs. Several calculations assume at most the firmware-provided stripe count and commonly access stripe index 1 in split paths, so unexpected stripe counts would be risky.

Grid width and slice calculations guard against zero in key places, but many later divisions depend on validated geometry from `imgu_css_fmt_try()`. User parameters are selectively trusted when `use` flags are set, making validation coverage important for statistics grids and accelerator dimensions.

`imgu_css_cfg_vmem0()` sets `i = IPU3_UAPI_ISP_TNR3_VMEM_LEN` before initializing only one XNR3 LUT index, which is suspicious if the intended behavior is to initialize a full XNR3 VMEM table. The report does not change code, but that path merits focused testing.

## Test/Build Signals

Build coverage should include this file with the IPU3 staging media driver enabled because almost all structures are compile-time ABI-sensitive. Useful runtime signals are successful `imgu_css_start_streaming()`, successful default `imgu_css_set_parameters(css, pipe, NULL)`, no `-EINVAL`/`-EPROTO` from parameter submission, no firmware assertion events, and valid output/VF frames across one-stripe and two-stripe binaries.

Geometry tests should cover equal-size output, downscaled VF output, tiled NV12 output, BDS scaling limits, minimum resolutions, two-stripe high-width frames, and user-updated AF/AWB/AE/shading grids.
