# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-dpi-defs.h

## Purpose
This header defines the CSR map and field layouts for the Octeon DPI block, the DMA/packet interface used to drive DMA engines, request queues, error handling, and SLI port interaction.

## Important APIs/Data Structures
- Address macros cover global control (`CVMX_DPI_CTL`, `DMA_CONTROL`, `REQ_GBL_EN`), interrupts (`INT_REG`, `INT_EN`), per-engine state (`DMAX_*`, `DMA_ENGX_EN`, `ENGX_BUF`), request/error controls, and SLI port configuration.
- `static inline uint64_t CVMX_DPI_SLI_PRTX_ERR(unsigned long offset)` is the one behavioral helper, selecting the correct error CSR based on family/pass.
- Unions `cvmx_dpi_*` provide typed access to the many control and status registers.

## Control Flow
Most content is declarative, but `CVMX_DPI_SLI_PRTX_ERR()` branches on `cvmx_get_octeon_family()` and specific `OCTEON_IS_MODEL(...)` checks to resolve family/pass-specific register offsets. Operationally, consumers configure engines and buffers, ring doorbells, monitor in-flight counts, and react to interrupts or request errors.

## Dependencies
- Requires the Octeon family-detection helpers and `CVMX_ADD_IO_SEG(...)`.
- Endian-sensitive union layouts depend on `__BIG_ENDIAN_BITFIELD`.
- Assumes callers manage valid engine and port index ranges.

## Integration Points
- DMA-engine bring-up uses `DMA_CONTROL`, `DMA_ENGX_EN`, `ENGX_BUF`, and per-engine request-bank CSRs.
- Error handling integrates through `REQ_ERR_*`, `PKT_ERR_RSP`, `DMAX_ERR_RSP_STATUS`, and `INT_*`.
- SLI-facing code uses `SLI_PRTX_CFG`, `SLI_PRTX_ERR`, and `SLI_PRTX_ERR_INFO`.

## Risks
- The family/pass-specific `SLI_PRTX_ERR` mapping is easy to get wrong if callers bypass the helper and hardcode addresses.
- There are many per-engine CSRs with similar names; copy/paste mistakes can configure the wrong engine.
- Raw register access gives no protection against enabling engines before buffers or request banks are valid.

## Test/Build Signals
- Build signal is successful compilation in DPI/DMA driver paths.
- Runtime validation includes DMA-engine enablement, request completion, interrupt handling, and expected error/status reporting across different Octeon families.
