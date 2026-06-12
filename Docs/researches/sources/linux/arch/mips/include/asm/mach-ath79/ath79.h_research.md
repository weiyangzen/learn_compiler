# Research: sources/linux/arch/mips/include/asm/mach-ath79/ath79.h

## Purpose
This is the central ATH79 SoC identity and low-level MMIO helper header. It declares the SoC enum, exported SoC/revision globals, detection predicates, DDR flush and PCI window helpers, and raw access wrappers for PLL and reset register spaces.

## Important APIs/Data Structures
The main data structure is `enum ath79_soc_type`. The main APIs are the `soc_is_*()` inline selectors, `ath79_ddr_wb_flush()`, `ath79_ddr_set_pci_windows()`, `ath79_pll_wr()/ath79_pll_rr()`, `ath79_reset_wr()/ath79_reset_rr()`, and `ath79_device_reset_set()/clear()`. The exported MMIO bases `ath79_pll_base` and `ath79_reset_base` are also part of the contract.

## Control Flow
Boot code initializes `ath79_soc`, `ath79_soc_rev`, and the MMIO base pointers. Higher-level init code branches via `soc_is_*()` to select register layouts and devices. Reset and PLL helpers then provide the write/read path for clock configuration and peripheral reset sequencing, with `ath79_reset_wr()` doing an immediate read-back flush.

## Dependencies
The header depends on `linux/types.h` and `linux/io.h` for `u32`, `__iomem`, and raw MMIO accessors. It also depends logically on the register offsets defined in `ar71xx_regs.h`, although that header is not directly included here.

## Integration Points
This file ties together SoC detection, clock/reset control, DDR flush handling, and device reset orchestration. Any ATH79 subsystem that needs SoC specialization or reset/PLL access can use this header instead of hard-coding register access.

## Risks
Because the helpers are thin wrappers around raw MMIO, incorrect register offsets or an uninitialized base pointer will fail catastrophically. The SoC predicates also encode family equivalence decisions, so stale enum coverage can cause new silicon to fall into the wrong path or `UNKNOWN`.

## Test/Build Signals
Compile-time signals are straightforward because the file is small and inline-heavy. Runtime signals are more important: correct SoC identification, stable reset deassertion, successful PLL reads/writes, and absence of hangs when DDR flush or device reset helpers are invoked.
