# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c

## Purpose

This file provides the SDMA v4.4.0 RAS helper implementation used by the broader SDMA v4.0 driver path. It does not define a full SDMA IP block. Instead, it exports `sdma_v4_4_ras`, which supplies hardware operations for querying and resetting SDMA error counters on v4.4.0-style SDMA instances.

## Important APIs and Data Structures

- `sdma_v4_4_ras`: exported `struct amdgpu_sdma_ras` containing a RAS block with `sdma_v4_4_ras_hw_ops`.
- `sdma_v4_4_ras_hw_ops`: hardware operations table with `query_ras_error_count` and `reset_ras_error_count`.
- `sdma_v4_4_ras_fields`: table mapping named SDMA memory/buffer error fields to EDC counter registers and bitfields.
- `sdma_v4_4_get_reg_offset()`: helper that derives per-instance register addresses from SDMA0 base plus fixed offsets for instances 1 through 4.
- Query helpers split field decoding by register offset so `regSDMA0_EDC_COUNTER` and `regSDMA0_EDC_COUNTER2` can be processed independently.

## Control Flow

RAS query begins with `sdma_v4_4_query_ras_error_count()`, which iterates over `adev->sdma.num_instances` and calls `sdma_v4_4_query_ras_error_count_by_instance()`. Per instance, the code reads `EDC_COUNTER` and `EDC_COUNTER2`, then passes nonzero values to `sdma_v4_4_get_ras_error_count()`. That helper filters the field table by register offset, extracts each SED counter, logs detected fields, and accumulates a total.

The accumulated v4.4 count is added to `err_data->ue_count`; `err_data->ce_count` is set to zero because the comments state this SDMA RAS model does not support correctable errors and treats the detected single-bit condition as uncorrectable for reporting.

Reset flow is `sdma_v4_4_reset_ras_error_count()`. When SDMA RAS is supported, it iterates all instances and writes zero to both EDC counter registers for each instance.

## Dependencies

The file depends on AMDGPU core structures from `amdgpu.h`, SDMA 4.4.0 register offset and mask headers, SOC15 register macros, and RAS helpers from `amdgpu_ras.h`. It relies on `adev->reg_offset[SDMA0_HWIP]`, `adev->sdma.num_instances`, `amdgpu_ras_is_supported()`, `RREG32()`, and `WREG32()`.

## Integration Points

- `sdma_v4_0.c` includes `sdma_v4_4.h` and assigns `adev->sdma.ras = &sdma_v4_4_ras` for SDMA IP version 4.4.0.
- The exported RAS object is consumed by common AMDGPU SDMA RAS initialization and error reporting paths.
- Per-instance register offsets assume a v4.4.0 layout with up to five instances and fixed offsets from SDMA0 base.

## Risks

- Register instance offsets are hard-coded. If a later v4.4-like device changes layout, this helper can read or write the wrong registers.
- The field `SDMA_MC_RDRET_BUF_SED` references the `SDMA_MC_WR_ADDR_FIFO_SED` mask field, which may be intentional aliasing or a copy/paste risk.
- The query path sets `ce_count = 0`, potentially overwriting a value initialized by a caller if the same `ras_err_data` is shared across blocks.
- Only single-error-detected fields are considered; double-bit or multiple-bit detection is explicitly unsupported here.
- The helper returns no error from query-by-instance even if register reads produce unexpected values.

## Test and Build Signals

Build validation requires the SDMA 4.4.0 register headers and the exported `sdma_v4_4_ras` declaration in `sdma_v4_4.h` to match. Runtime signals are RAS query logs for detected fields, `ue_count` accumulation in `ras_err_data`, and successful clearing by zero writes to both EDC counter registers. There are no ring tests or IP lifecycle tests in this file because it is RAS-only.
