# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_data.c

## Purpose
This file provides generation-2 hardware helpers outside the raw CSR layer: accelerator/AE counting, ECC enabling, SR-IOV thread mapping control, admin/arbiter metadata, interrupt enablement, capability-mask derivation, watchdog programming, and compression/decompression request-template setup.

## Important APIs/Data Structures
- Topology/capability helpers: `adf_gen2_get_num_accels()`, `adf_gen2_get_num_aes()`, `adf_gen2_get_accel_cap()`.
- Hardware setup helpers: `adf_gen2_enable_error_correction()`, `adf_gen2_cfg_iov_thds()`, `adf_gen2_enable_ints()`, `adf_gen2_set_ssm_wdtimer()`.
- Metadata fillers: `adf_gen2_get_admin_info()` and `adf_gen2_get_arb_info()`.
- Compression ops: `adf_gen2_init_dc_ops()` with internal builders for `QAT_DEFLATE`.

## Control Flow
Most functions are small one-pass register or mask manipulators. Error-correction and watchdog setup iterate the AE or accelerator masks and program per-unit registers. `adf_gen2_get_accel_cap()` starts from a full feature mask, reads legacy fuses from PCI config space, then clears capabilities according to disabled slices and power-gating bits. The compression builders branch on the requested algorithm and fill firmware request headers/config words, returning `-EINVAL` for unsupported algorithms.

## Dependencies
The file depends on hardware constants from `adf_gen2_hw_data.h`, generic driver helpers from `adf_common_drv.h`, PCI config-space access, and compression firmware structures from `icp_qat_fw_comp.h` and `icp_qat_hw.h`.

## Integration Points
These helpers populate function pointers or metadata consumed by higher-level QAT initialization and service code. The capability mask feeds service availability decisions, the DC ops fill request templates used by compression paths, and the admin/arbiter info supports shared admin/mailbox logic.

## Risks
Capabilities are derived from multiple fuse and strap sources; any mismatch between this logic and actual SKU wiring would expose or hide services incorrectly. Several functions directly program hardware without local rollback. The DC builders only support `QAT_DEFLATE`, so callers must not assume broader gen2 compression algorithm coverage.

## Test/Build Signals
Every public helper is exported with `EXPORT_SYMBOL_GPL`, showing strong reuse. The file’s success signals are mostly indirect: correct service discovery, interrupt delivery, working ECC/SSM watchdog behavior, and successful compression request execution with the generated template words.
