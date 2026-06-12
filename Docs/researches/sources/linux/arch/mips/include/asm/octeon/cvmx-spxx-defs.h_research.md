# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-spxx-defs.h

## Purpose
`cvmx-spxx-defs.h` defines the CSR map for the SPXx SPI4 receive-side/status block, including clocks, deskew/debug, interrupt reporting, backpressure, and training controls.

## Important APIs/data structures
- Address macros group the register families: interrupt registers (`INT_REG/MSK/SYNC/DAT`), clock and training registers (`CLK_CTL`, `CLK_STAT`, `TRN4_CTL`), deskew debug (`DBG_DESKEW_*`), counters (`BCKPRS_CNT`, `TPA_ACC`, `TPA_MAX`), and control/error CSRs (`ERR_CTL`, `DRV_CTL`, `TPA_SEL`).
- `__cvmx_interrupt_spxx_int_msk_enable()` is declared externally, suggesting platform interrupt glue consumes these definitions.
- Representative unions:
  - `cvmx_spxx_clk_ctl` and `cvmx_spxx_clk_stat` for clock/training state.
  - `cvmx_spxx_dbg_deskew_ctl/state` for manual deskew inspection and stepping.
  - `cvmx_spxx_int_*` for interrupt enable/status/data payloads.
  - `cvmx_spxx_drv_ctl` with family-specific `cn38xx` and `cn58xx` drive-compensation fields.

## Control flow
- This header is declarative. Runtime flow is typically: configure clock/training knobs, monitor `CLK_STAT`, adjust deskew if required, then unmask and process interrupt causes through the `INT_*` CSRs.
- Interrupt code likely reads `INT_REG`, decodes additional payload from `INT_DAT`, and acknowledges/synchronizes via `INT_SYNC`.

## Dependencies
- Requires `CVMX_ADD_IO_SEG()` from the Octeon MMIO layer.
- Uses 64-bit integer typedefs and endianness guards.

## Integration points
- Consumed by SPI4 link bring-up, diagnostics, and interrupt handlers.
- Ties closely to `cvmx-spi.h` higher-level sequencing but stays at the register-definition level.

## Risks
- `DRV_CTL` changes by family; using the wrong layout can misprogram signal levels.
- Deskew/debug registers expose low-level timing control, which is easy to misuse outside controlled bring-up code.
- Interrupt bits are hardware-specific and often sticky; correct clear/ack flow must be implemented by the caller.

## Test/build signals
- Header-only register definitions; build coverage comes from SPI4 users and interrupt code that include it.
- No SPI4 hardware validation or compile run was performed here.
