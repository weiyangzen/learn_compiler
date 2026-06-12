# Research: sources/linux/drivers/clk/pxa/clk-pxa2xx.h

## Purpose
Defines the low-level PXA2xx clock-control and CKEN register offsets plus the bitfields shared by the PXA25x and PXA27x clock implementations.

## Important APIs/Data Structures
- Register offsets `CCCR`, `CCSR`, `CKEN`, and `OSCC`.
- Bit masks for CPU/memory multiplier fields such as `CCCR_N_MASK`, `CCCR_M_MASK`, `CCCR_L_MASK`, and `CCSR_N2_SHIFT`.
- Control bits like `CCCR_CPDIS_BIT`, `CCCR_PPDIS_BIT`, `CCCR_LCD_26_BIT`, and `CCCR_A_BIT`.
- A long list of `CKEN_*` bit definitions used to author the SoC-specific CKEN descriptor tables.
- Oscillator bits `OSCC_OON` and `OSCC_OOK`.

## Control Flow
This header has no runtime control flow. It provides the raw constants used by the PXA25x and PXA27x source files when decoding current clock state or programming CKEN and oscillator behavior.

## Dependencies
Consumed by `clk-pxa25x.c` and `clk-pxa27x.c`, and indirectly by the common PXA helper layer through those callers.

## Integration Points
Centralizes the register and bitfield contract shared across the PXA2xx clock drivers so their CKEN tables, rate calculations, and mode-detection logic stay aligned with hardware layout.

## Risks
These definitions are reused across many calculations and CKEN descriptors, so a single incorrect bit number can skew rate math and peripheral gating simultaneously. Alias macros such as `CKEN_ASSP`/`CKEN_USBHOST` and `CKEN_OSTIMER`/`CKEN_NSSP` reflect SoC-specific reuse of bit positions and require careful interpretation.

## Test/Build Signals
Any build covering both PXA25x and PXA27x exercises the header broadly. Runtime validation comes from correct reported clock rates and working enablement of peripherals addressed through the `CKEN_*` bit definitions.
