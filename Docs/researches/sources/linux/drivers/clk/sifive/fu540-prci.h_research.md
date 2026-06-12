# Research: sources/linux/drivers/clk/sifive/fu540-prci.h

## Purpose
This header supplies FU540-specific PRCI clock descriptors and WRPLL integration metadata. It adapts the generic PRCI implementation to the FU540's exact PLL set and clock topology.

## Important APIs/Data Structures
- Three `struct __prci_wrpll_data` instances describe the CFG0/CFG1 offsets and any bypass-control callbacks for `corepll`, `ddrpll`, and `gemgxlpll`.
- `sifive_fu540_prci_wrpll_clk_ops`, `sifive_fu540_prci_wrpll_ro_clk_ops`, and `sifive_fu540_prci_tlclksel_clk_ops` define which generic callbacks are exposed for each clock type.
- `__prci_init_clocks_fu540[]` is the SoC-specific `struct __prci_clock` array used during registration.
- `prci_clk_fu540` packages the array and element count for `of_match` lookup.

## Control Flow
There is no executable flow here. At probe time, `sifive-prci.c` retrieves `prci_clk_fu540` from DT match data, then iterates `__prci_init_clocks_fu540[]` to register clocks and preload WRPLL config caches.

## Dependencies
- DT binding IDs from `dt-bindings/clock/sifive-fu540-prci.h`.
- Generic PRCI types and function prototypes from `sifive-prci.h`.

## Integration Points
- Consumed by `sifive-prci.c` through the `of_device_id` table.
- The bypass callbacks couple FU540's core PLL programming to the mux-control helpers implemented in `sifive-prci.c`.

## Risks
- The file uses static mutable descriptor objects for WRPLL metadata; probe-time code assumes one coherent set of offsets and callbacks for the SoC.
- Misstated parent names or offsets here would produce a structurally valid but incorrect clock tree.

## Test/Build Signals
- Build coverage comes from compiling this header into `sifive-prci.c`.
- Runtime validation happens when FU540 probe succeeds and all described clocks register under the provider.
