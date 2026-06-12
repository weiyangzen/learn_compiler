# Research: sources/linux/drivers/clk/sifive/sifive-prci.c

## Purpose
This file is the executable SiFive PRCI driver. It implements low-level PRCI register access, WRPLL packing/unpacking and rate control, mux/bypass switching helpers, PCIe auxiliary clock gating, reset-controller registration, and DT-based clock-provider probe.

## Important APIs/Data Structures
- `struct __prci_data` holds the mapped register base, reset-controller state, and onecell clock table for one PRCI instance.
- Private helpers `__prci_readl()`, `__prci_writel()`, `__prci_wrpll_unpack()`, `__prci_wrpll_pack()`, `__prci_wrpll_read_cfg0()`, and `__prci_wrpll_write_cfg*()` are the register-programming core.
- Public CCF callbacks include `sifive_prci_wrpll_recalc_rate()`, `sifive_prci_wrpll_determine_rate()`, `sifive_prci_wrpll_set_rate()`, `sifive_prci_clock_enable()`, `sifive_prci_clock_disable()`, `sifive_prci_tlclksel_recalc_rate()`, and `sifive_prci_hfpclkplldiv_recalc_rate()`.
- `__prci_register_clocks()` and `sifive_prci_probe()` own provider/reset setup.

## Control Flow
Probe starts by selecting a SoC-specific `struct prci_clk_desc` from DT match data, allocating `struct __prci_data`, mapping the PRCI register range, and configuring a `reset_simple` controller on the PRCI reset register bank. It then calls `__prci_register_clocks()`, which validates that exactly two parent clocks exist, iterates the matched clock descriptors, preloads WRPLL config caches where applicable, registers each `clk_hw`, and finally publishes a onecell provider.

At runtime, rate recalculation reads the cached or live WRPLL configuration and delegates arithmetic to the Analog Bits WRPLL helper library. Rate changes reconfigure the cached WRPLL state, optionally switch downstream muxes into bypass, rewrite CFG0, and delay for the hardware lock interval. Separate helpers control mux registers for core-clock, corepll-select, and hfpclkpll-select paths, while PCIe AUX uses a simple on/off bit with readback as a barrier.

## Dependencies
- Linux MMIO, DT, platform-driver, module, and delay infrastructure.
- Generic PRCI types/macros from `sifive-prci.h`.
- SoC-specific descriptor headers `fu540-prci.h` and `fu740-prci.h`.
- Analog Bits WRPLL helper functions from the selected clock library.

## Integration Points
- Exposes both a clock provider and a reset controller from one platform driver.
- Consumes match data from the FU540/FU740 headers to avoid SoC-specific probe branching in the main code.
- Publishes CCF clocks that downstream RISC-V platform devices reference by DT names.

## Risks
- The driver assumes sole control of PRCI resources; external firmware or concurrent writers would invalidate cached WRPLL state.
- Parent-count enforcement is strict, so DT mistakes fail probe entirely.
- Safe retuning depends on the correctness of bypass callback ordering; a wrong callback pairing can produce glitchy transitions.

## Test/Build Signals
- Probe logs explicit errors for reset-controller registration failure, bad parent count, clock registration failure, and provider publication failure.
- Runtime behavior can be inferred from correct reported rates and working reset lines.
- There are no standalone tests; reliability depends on hardware validation and compile-time linkage to the WRPLL helper library.
