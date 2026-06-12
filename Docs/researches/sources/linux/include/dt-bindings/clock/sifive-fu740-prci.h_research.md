# Research: sources/linux/include/dt-bindings/clock/sifive-fu740-prci.h

## Purpose
`sources/linux/include/dt-bindings/clock/sifive-fu740-prci.h` is the Devicetree clock binding header for SiFive FU740 PRCI binding. Its job is to publish stable symbolic IDs for the FU740 PLL, bus, and auxiliary clock IDs, so board descriptions and clock-provider code can agree on integer clock specifiers without embedding raw numbers.

## Important APIs/data structures
The public API is the set of `#define` constants in the header. The header declares 10 preprocessor constants; 9 carry literal numeric IDs with range `0..8`. Representative exported symbols include `FU740_PRCI_CLK_COREPLL`, `FU740_PRCI_CLK_DDRPLL`, `FU740_PRCI_CLK_GEMGXLPLL`, `FU740_PRCI_CLK_DVFSCOREPLL`, `FU740_PRCI_CLK_HFPCLKPLL`, `FU740_PRCI_CLK_CLTXPLL`, `FU740_PRCI_CLK_TLCLK`, `FU740_PRCI_CLK_PCLK`, `FU740_PRCI_CLK_PCIE_AUX`. Header guard `__DT_BINDINGS_CLOCK_SIFIVE_FU740_PRCI_H` protects the exported namespace. The file is organized by sections such as `Clock indexes for use by Device Tree data and the PRCI driver`. Dominant macro families are `FU740`, ``, which map to clock-type or block-name prefixes rather than C objects.

## Control flow
There is no executable control flow. Devicetree consumers place these integer IDs in clock specifiers, and the corresponding provider interprets the index to return a fixed output, PLL, gate, or bus clock.

## Dependencies
It has no `#include` dependencies. The only language dependency is the C preprocessor, and the file defines no structs, functions, or inline helpers. The `PRCI` prefix ties these IDs to SiFive power-reset-clock-interrupt controller clock outputs.

## Integration points
The integration contract is the `clocks = <&provider ID>` style Devicetree specifier, plus any in-kernel provider arrays that use the same IDs when registering clocks. The relevant provider role is FU740 PRCI provider. Count or sentinel macros, when present, bound provider tables and are useful for allocation and validation.

## Risks
Because the namespace is small and positional, accidental renumbering is the primary compatibility risk. Consumers compiled from DTS will still build, but the provider could hand back the wrong clock if an ID changes meaning. Another risk is name-level ambiguity: many symbols differ only by bus prefix, instance number, or source/frac/mux suffix, so reviewers need to check the exact macro rather than the peripheral family alone.

## Test/build signals
This header is validated mostly by compilation of DTS/DTSI files and clock-provider C code that include it. Useful signals are preprocessor success, dt-binding checks that accept the clock specifier cell values, and boot/runtime logs showing consumers can acquire their named clocks without `-ENOENT` or invalid-index failures. For research purposes, the file is self-contained and can be syntax-checked by confirming all exported IDs remain unique within the intended namespace or intentionally banked where documented.
