# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4.c

## Purpose

This file implements GFX 9.4 RAS support for AMDGPU. It maps many graphics-core EDC counter registers and bit fields into the AMDGPU RAS framework, queries and clears SRAM/UTC error counts, reports EA fatal-status indicators, and exports `gfx_v9_4_ras` for registration by higher-level GFX code.

## Important APIs/Data Structures

- `gfx_v9_4_edc_counter_regs[]`: table of EDC counter registers with shader-engine and instance iteration dimensions.
- `gfx_v9_4_ras_fields[]`: field table that maps named GFX subblocks to SEC/DED bit masks and shifts inside EDC registers.
- UTC memory-name arrays: `vml2_mems`, `vml2_walker_mems`, `utcl2_router_mems`, `atc_l2_cache_2m_mems`, and `atc_l2_cache_4k_mems` provide readable labels for indexed UTC/ATC ECC counters.
- `gfx_v9_4_ras_ops`: `amdgpu_ras_block_hw_ops` with `query_ras_error_count`, `reset_ras_error_count`, and `query_ras_error_status`.
- `gfx_v9_4_ras`: exported `struct amdgpu_gfx_ras` wrapper that points at the ops table.

## Control Flow

`gfx_v9_4_query_ras_error_count()` is the main count path. It first checks `amdgpu_ras_is_supported()`, zeroes the caller's `ras_err_data`, locks `adev->grbm_idx_mutex`, iterates `gfx_v9_4_edc_counter_regs`, selects each SE/instance with `gfx_v9_4_select_se_sh()`, reads the selected register, and decodes nonzero values through `gfx_v9_4_ras_error_count()`. After restoring broadcast selection and unlocking, it queries UTC/ATC indexed ECC counters through `gfx_v9_4_query_utc_edc_status()`.

`gfx_v9_4_reset_ras_error_count()` follows the same register and UTC index spaces, but uses reads or control writes to clear counters. `gfx_v9_4_query_ras_error_status()` scans `GCEA_ERR_STATUS` across EA instances and logs SDP read/write/parity conditions before reset handling.

## Dependencies

The file depends on AMDGPU core headers (`amdgpu.h`, `amdgpu_gfx.h`, `amdgpu_pm.h`), SOC15 register helpers (`soc15.h`, `soc15d.h`, `soc15_common.h`), generated GFX 9.4.1 register offset/mask headers, and RAS framework types in `amdgpu_ras.h`. Register access uses `RREG32`, `WREG32_SOC15`, `WREG32_SOC15_RLC_SHADOW`, `SOC15_REG_ENTRY_OFFSET`, `REG_GET_FIELD`, and `SOC15_REG_FIELD`.

## Integration Points

- The exported `gfx_v9_4_ras` object is the integration point for the AMDGPU RAS block manager.
- Error totals are returned through `struct ras_err_data`, using `ce_count` for SEC and `ue_count` for DED.
- Indexed GRBM register access is serialized with `adev->grbm_idx_mutex` so it can coexist with other code that changes `GRBM_GFX_INDEX`.
- Logging uses `dev_info()` for counted subblock errors and `dev_warn()` for EA status conditions that may be fatal.

## Risks

- Register tables must match hardware instance counts. A stale `se_num` or `instance` can miss counters or read invalid targets.
- `gfx_v9_4_select_se_sh()` must restore broadcast selection after indexed reads; failing to do so can affect unrelated register programming.
- UTC/ATC counter handling relies on side effects of index and data/control registers. Incorrect clear values or index ranges can leave stale counters or erase evidence too early.
- Some field entries have SEC-only or DED-only masks. Code that assumes both are always present would miscount these entries, although this file's decoder handles zero masks by producing zero counts.

## Test/Build Signals

- Build signals include successful compilation against the GFX 9.4.1 generated register headers and the RAS ops structure.
- Runtime signals include `dev_info` messages naming expected GFX subblocks when ECC counters are injected or present, and `ras_err_data` counts matching hardware counter values.
- Reset validation should show counters returning to zero after `reset_ras_error_count`.
- EA status validation should log `GCEA err detected` for nonzero SDP read/write/parity status bits.
