# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-params.c

## Purpose

`rkisp1-params.c` implements the Rockchip ISP1 parameters metadata output device. It accepts userspace-provided ISP configuration buffers, validates and stages them through videobuf2, and applies them to ISP hardware registers at frame-synchronized points. The file covers both the fixed legacy parameter format (`V4L2_META_FMT_RK_ISP1_PARAMS`) and the extensible block-based format (`V4L2_META_FMT_RK_ISP1_EXT_PARAMS`).

The implementation is also the central configuration dispatcher for many ISP processing and measurement blocks: DPCC, BLS, LSC, degamma/gamma, AWB gains and measurement, AEC, AFM, histogram, color processing, image effects, denoise pre-filter, companding, and WDR.

## Important APIs/Data Structures

- `rkisp1_params_formats[]` describes the two supported metadata output formats and their buffer sizes.
- `union rkisp1_ext_params_config` overlays all supported extensible parameter block payloads behind a common block header.
- `rkisp1_ext_params_handlers[]` maps extensible block type IDs to handlers, block groups, and required hardware feature bits.
- `rkisp1_ext_params_block_types_info[]` provides block-size metadata for `v4l2_isp_params_validate_buffer()`.
- `struct rkisp1_params_ops` instances, `rkisp1_v10_params_ops` and `rkisp1_v12_params_ops`, select hardware-version-specific register programming for LSC table packing, gamma out, AWB, AEC, histogram, and AFM.
- The VB2 queue stores `struct rkisp1_params_buffer` objects, each with an internal `cfg` scratch copy allocated in `rkisp1_params_vb2_buf_init()`.
- Public driver entry points in this file include `rkisp1_params_register()`, `rkisp1_params_unregister()`, `rkisp1_params_isr()`, `rkisp1_params_pre_configure()`, `rkisp1_params_post_configure()`, and `rkisp1_params_disable()`.

## Control Flow

- Registration starts in `rkisp1_params_register()`: it initializes locks and lists, sets up a `V4L2_BUF_TYPE_META_OUTPUT` VB2 queue, chooses v10/v12 ops from `rkisp1->info->isp_ver`, initializes the supported-blocks control, and registers a video node named `rkisp1_params`.
- Userspace discovers and selects the metadata format through the meta-output ioctl handlers. `rkisp1_params_s_fmt_meta_out()` rejects format changes while the queue is busy and updates `params->metafmt`.
- Buffer setup clamps requested buffer counts to two through eight buffers. Fixed-format buffers must have payload size exactly equal to `struct rkisp1_params_cfg`; extensible buffers are size-checked and block-validated through V4L2 ISP helpers before being queued.
- Queued buffers are copied into driver-owned scratch memory during `buf_prepare`, then linked onto `params->params` under `config_lock` in `buf_queue`.
- `rkisp1_params_pre_configure()` programs default 3A and color-space state before streaming, optionally applying the first queued buffer's non-LSC blocks. `rkisp1_params_post_configure()` applies LSC after ISP start because some hardware gates LSC RAM access behind ISP enable.
- During frame interrupt handling, `rkisp1_params_isr()` takes the first queued params buffer, dispatches fixed or extensible configuration, sets `RKISP1_CIF_ISP_CTRL_ISP_CFG_UPD`, and completes the buffer with the frame sequence on which the parameters will take effect.
- Fixed-format dispatch is split into `rkisp1_isp_isr_other_config()`, `rkisp1_isp_isr_lsc_config()`, and `rkisp1_isp_isr_meas_config()`. Extensible dispatch walks the block list in `rkisp1_ext_params_config()` and filters by block group and feature availability.

## Dependencies

- Depends on V4L2 and videobuf2 metadata infrastructure: `v4l2_ioctl_ops`, `v4l2_file_operations`, `vb2_ops`, `vb2_vmalloc_memops`, and V4L2 ISP parameter validation helpers.
- Depends on `rkisp1-common.h` for device structures, feature flags, register accessors, block structs, and helper APIs such as `rkisp1_has_feature()` and `rkisp1_bls_swap_regs()`.
- Depends heavily on register and bitfield definitions from `rkisp1-regs.h` through the common header.
- Uses Linux helpers such as `FIELD_PREP`, `BUILD_BUG`/static assertions, `kvmalloc`, spinlocks, mutexes, list management, and safe string copy.

## Integration Points

- Userspace 3A/ISP control software integrates through the params video node as a metadata-output queue and can choose fixed or extensible parameter ABI.
- The ISP interrupt path calls `rkisp1_params_isr()` to apply the next queued configuration in frame cadence.
- ISP stream setup calls `rkisp1_params_pre_configure()` and `rkisp1_params_post_configure()` to establish defaults and safely handle LSC timing.
- The stats node is the natural counterpart: params configures measurement engines, and `rkisp1-stats.c` returns AWB/AEC/AFM/histogram/BLS results.
- Hardware feature bits gate optional blocks such as BLS and companding; unsupported extensible blocks are skipped rather than programmed.

## Risks

- Register enable bits are often preserved while rewriting config fields. Any change that writes whole control registers without preserving enable state can break frame-synchronized operation.
- Fixed and extensible paths must remain semantically aligned. Adding a block to one path without corresponding validation, handler metadata, and feature gating creates ABI or hardware mismatches.
- LSC programming is timing-sensitive because table SRAM is double-buffered and may require ISP enable before access. Moving LSC application earlier can fail on hardware that gates LSC RAM.
- Extensible block parsing depends on prior V4L2 validation. Handler lookup assumes block types are valid after validation, so bypassing validation would risk out-of-bounds table access.
- `enabled_blocks` tracks enable state across extensible buffers. Stop-streaming resets it; missing resets or incorrect block flags could leave modules unexpectedly enabled.
- Several v10/v12 register layouts differ while sharing user-facing structs. Version-specific ops are the main guardrail against writing v12-packed values into v10 registers or the reverse.

## Test/Build Signals

- Compile coverage should catch missing register macros, struct field mismatches, and the `static_assert()` requiring handler and block-info table sizes to match.
- V4L2 smoke tests can enumerate `V4L2_META_FMT_RK_ISP1_PARAMS` and `V4L2_META_FMT_RK_ISP1_EXT_PARAMS`, set formats before queue allocation, and verify `-EBUSY` once buffers are active.
- Buffer validation tests should cover exact fixed-format payload size, undersized extensible buffers, unsupported block sizes, and valid multi-block extensible payloads.
- Runtime signals include params buffers completing with `VB2_BUF_STATE_DONE` at expected frame sequences and hardware behavior changes on the next frame after `ISP_CFG_UPD`.
- Regression-sensitive scenarios include switching v10/v12 hardware ops, applying LSC during stream start, stopping the params stream with queued buffers, and toggling feature-gated blocks such as BLS or companding.
