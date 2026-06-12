# Research: sources/linux/drivers/clk/sifive/fu740-prci.h

## Purpose
This header defines FU740-specific PRCI clock metadata, extending the generic PRCI driver to a larger set of PLL and derived clocks than FU540.

## Important APIs/Data Structures
- Multiple `struct __prci_wrpll_data` instances capture register offsets and bypass hooks for `corepll`, `ddrpll`, `gemgxlpll`, `dvfscorepll`, `hfpclkpll`, and `cltxpll`.
- Clock-op tables include WRPLL control, TL clock recalc, HFPCLK divider recalc, and PCIe auxiliary clock gate handling.
- `__prci_init_clocks_fu740[]` enumerates all PRCI-exposed FU740 clocks, including read-only derived clocks like `tlclk` and `pclk`.
- `prci_clk_fu740` is the match-data wrapper consumed by probe.

## Control Flow
Like the FU540 header, this file has no runtime logic by itself. Its arrays are selected by DT match data and then consumed sequentially by the generic registration loop in `sifive-prci.c`.

## Dependencies
- DT clock IDs from `dt-bindings/clock/sifive-fu740-prci.h`.
- Generic PRCI types and helpers from `sifive-prci.h`.

## Integration Points
- Bound into the driver's `of_match` table in `sifive-prci.c`.
- Relies on generic mux-switch helpers such as `sifive_prci_corepllsel_use_*()` and `sifive_prci_hfpclkpllsel_use_*()` implemented in the C file.

## Risks
- FU740 has more inter-PLL bypass relationships than FU540, so metadata mistakes here can corrupt safe retuning sequences.
- Parent naming is part of the DT-visible API; mismatches would break downstream clock consumers even if probe succeeds.

## Test/Build Signals
- Successful FU740 probe implies the descriptor table is coherent enough for registration.
- Build-time signal is limited to inclusion in `sifive-prci.c`; there are no local tests.
