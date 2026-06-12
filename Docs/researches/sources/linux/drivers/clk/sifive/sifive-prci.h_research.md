# Research: sources/linux/drivers/clk/sifive/sifive-prci.h

## Purpose
This header defines the generic PRCI register map, bitfield macros, runtime data structures, and exported helper prototypes shared by the SiFive PRCI implementation and SoC-specific descriptor headers.

## Important APIs/Data Structures
- Register offsets and masks cover PLL configuration registers, mux-status registers, auxiliary clock control, and reset lines for FU540/FU740-class PRCI blocks.
- `struct __prci_data` stores the mapped PRCI base, embedded `reset_simple_data`, and onecell clock table.
- `struct __prci_wrpll_data` combines the cached `wrpll_cfg`, optional bypass callbacks, and CFG0/CFG1 offsets for one WRPLL instance.
- `struct __prci_clock` and `struct prci_clk_desc` are the descriptor schema used by SoC-specific headers and the generic probe loop.

## Control Flow
This file itself has no executable flow, but it defines the interface that `sifive-prci.c` follows: probe receives a `prci_clk_desc`, fills `__prci_clock.pd`, optionally reads WRPLL state into `__prci_wrpll_data.c`, and then services CCF callbacks using these structures.

## Dependencies
- Linux CCF, platform-device, and reset-simple headers.
- The Analog Bits WRPLL configuration type from `<linux/clk/analogbits-wrpll-cln28hpc.h>`.

## Integration Points
- Included by `sifive-prci.c` and both SoC-specific PRCI descriptor headers.
- Encodes the shared register layout assumptions across FU540 and FU740 support.
- Its prototypes expose the generic helper layer reused by SoC-specific `clk_ops` tables.

## Risks
- The header mixes two concerns: raw PRCI register layout and Linux integration structs. Any hardware-layout change ripples into both descriptor and implementation code.
- The fixed `EXPECTED_CLK_PARENT_COUNT` embeds a DT contract that can reject future SoCs unless the implementation is generalized.

## Test/Build Signals
- Compile-time inclusion across all SiFive PRCI translation paths gives broad interface coverage.
- Runtime correctness is indirectly validated when the descriptor headers and `sifive-prci.c` agree on offsets and field definitions.
