# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.c

## Purpose
Implements DCN3.2 MMHUBBUB MCIF writeback programming, adding a warmup operation and generation-specific buffer/arbitration register layout while reusing DCN20 common helpers.

## Important APIs/Data Structures
- `mmhubbub32_warmup_mcif()` programs a memory warmup range, waits for completion interrupt, acknowledges it, and disables warmup.
- `mmhubbub32_config_mcif_buf()` programs four luma/chroma buffer address pairs, sizes, pitch, and address fence.
- `mmhubbub32_config_mcif_arb()` programs timing, watermarks, QoS, slice size, and arbitration slice for DCN3.2 layout.
- `dcn32_mmhubbub_construct()` installs `dcn32_mmhubbub_funcs`.

## Control Flow
Warmup shifts the start address and region parameters by five bits, enables warmup with software interrupt, waits on `MMHUBBUB_WARMUP_SW_INT_STATUS`, acknowledges, and disables. Buffer and arbitration programming follow the same high-level flow as DCN20 but use DCN3.2 register locations and changed arbitration-size meanings. The function table reuses DCN20 enable/disable, IRQ config, and frame dump.

## Dependencies
- Includes `reg_helper.h`, `resource.h`, `mcif_wb.h`, and `dcn32_mmhubbub.h`.
- Uses `dcn30_mmhubbub` storage and DCN20 helper functions declared by included headers.

## Integration Points
- Provides `mcif_wb_funcs` for DCN3.2 writeback instances.
- The warmup hook integrates with callers that need memory/cache warmup before writeback capture.
- Register table data is supplied by DCN3.2 resource initialization.

## Risks
- Warmup relies on interrupt status becoming set within the `REG_WAIT` polling window.
- Address and region values are shifted by five bits; unaligned inputs can be truncated.
- DCN3.2 changed arbitration slice unit comments, so parameter interpretation must match caller generation.

## Test/Build Signals
- Build validates DCN30/DCN32 register-table compatibility and reused DCN20 helper symbols.
- Runtime signals include successful warmup completion, writeback capture, and absence of MCIF overrun.
