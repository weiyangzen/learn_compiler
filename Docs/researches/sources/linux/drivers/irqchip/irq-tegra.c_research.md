# Research: sources/linux/drivers/irqchip/irq-tegra.c

## Purpose
This file implements NVIDIA Tegra's legacy interrupt controller as a hierarchical wrapper around a parent GIC domain. It controls per-ICTLR CPU enable/pending registers and preserves wake configuration across system sleep.

## Important APIs/Data Structures
`struct tegra_ictlr_soc` records expected controller count per compatible. `struct tegra_ictlr_info` stores up to six MMIO bases and, when PM sleep is enabled, saved COP/CPU enable/class registers and wake masks. `tegra_ictlr_chip` forwards most operations to the parent while programming local mask, EOI, retrigger, and wake state.

## Control Flow
`tegra_ictlr_init()` validates the parent domain, matches SoC data, maps each ICTLR register block, disables all CPU interrupts, routes them to IRQ, creates a hierarchical domain, and registers syscore PM hooks. Allocation validates a GIC SPI fwspec, assigns chip data to the relevant ICTLR base, then allocates the same fwspec in the parent domain. Suspend saves controller state, disables COP/CPU interrupts, and enables configured wake sources; resume restores saved state.

## Dependencies
The driver depends on OF match data, parent GIC-style irqdomain hierarchy, syscore PM, and direct MMIO register access.

## Integration Points
Compatible strings are `nvidia,tegra20-ictlr`, `nvidia,tegra30-ictlr`, and `nvidia,tegra210-ictlr`. It preserves the parent fwspec and provides local wake/mask behavior for SPI interrupts.

## Risks
Global `lic` and `num_ictlrs` make this a singleton. The driver warns but continues if mapped controller count differs from SoC data. Wake is handled locally and deliberately not forwarded to the GIC, so platform wake behavior depends on ICTLR state only.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime signals include the "interrupts forwarded" info log, correct hierarchy allocation for all mapped banks, PM suspend/resume restoration, and wake mask behavior.
