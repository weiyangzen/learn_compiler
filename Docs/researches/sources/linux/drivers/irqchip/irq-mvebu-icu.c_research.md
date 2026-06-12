# Research: sources/linux/drivers/irqchip/irq-mvebu-icu.c

## Purpose
This file supports the Marvell CP110 ICU, which converts wired ICU interrupts into MSI writes toward parent MSI domains. It handles both NSR level-style interrupts and SEI edge-style interrupts, plus legacy single-node bindings.

## Important APIs/Data Structures
`struct mvebu_icu` stores base and device. `struct mvebu_icu_msi_data` ties an ICU instance to subset metadata and one-time initialization state. `struct mvebu_icu_subset_data` describes ICU group and doorbell address register offsets. Two `msi_domain_template` objects define NSR and SEI wired-to-MSI behavior.

## Control Flow
`mvebu_icu_probe()` maps the ICU, detects legacy versus child subset bindings, clears existing NSR/SEI configuration, stores driver data, and either probes the legacy subset directly or populates child devices. `mvebu_icu_subset_probe()` obtains the parent platform MSI domain, chooses NSR or SEI template, and creates a device MSI domain. MSI translation validates parameter count, group, hwirq range, and forces SEI to edge-rising for new bindings. MSI message writes lazily initialize doorbell address registers, program `ICU_INT_CFG()` with message data, enable bit, type, and group, or clear the entry when the MSI message is zeroed.

## Dependencies
It depends on OF platform population, MSI device domains, platform MSI parent lookup, static keys for legacy binding behavior, and shared MSI helper infrastructure.

## Integration Points
The parent driver matches `"marvell,cp110-icu"`, while child subset drivers match `"marvell,cp110-icu-nsr"` and `"marvell,cp110-icu-sei"`. Legacy binding support treats the ICU node itself as NSR.

## Risks
The file notes SEI type forcing can make handling unreliable because ICU receives level interrupts while SEI is edge. SATA ICU IDs are special-cased and configure two entries together. Static legacy binding state applies globally to all ICU instances.

## Test/Build Signals
Signals include legacy and child-binding probe paths, parent MSI domain discovery, NSR clear doorbell programming, SEI set-only programming, hwirq range validation, and zero-message deconfiguration.
