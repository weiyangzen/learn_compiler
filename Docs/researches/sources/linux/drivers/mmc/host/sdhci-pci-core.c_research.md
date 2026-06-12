# Research: sources/linux/drivers/mmc/host/sdhci-pci-core.c

## Purpose

This file is the shared PCI SDHCI host-controller driver. It probes generic and vendor-specific PCI SDHCI devices, applies per-device fixup tables, allocates one SDHCI host per PCI slot/BAR, handles DMA, card-detect GPIO overrides, CQHCI integration for selected Intel devices, runtime/system PM, and many vendor quirks for Ricoh, ENE, Marvell, Intel, JMicron, SysKonnect, VIA, Realtek, O2Micro, Arasan, Synopsys, GLI, and AMD controllers.

## Important APIs/Data Structures

- `struct sdhci_pci_chip` and `struct sdhci_pci_slot` are the central PCI-side state objects used throughout the file through `sdhci-pci.h`.
- `struct sdhci_pci_fixes` tables describe per-device quirks, ops, private data size, probe/add/remove hooks, PM hooks, GPIO overrides, and runtime-PM policy.
- `sdhci_pci_ops` is the generic SDHCI operation table for PCI devices; vendor ops override clock, power, reset, signaling, IRQ, DMA, and CQE behavior.
- Intel-specific `struct intel_host` stores ACPI DSM capability state, drive strength, retune behavior, power-off need, GLK tuning workarounds, and LTR cache values.
- `pci_ids[]` maps PCI vendor/device/class IDs to fixup tables, including external fixups such as `sdhci_arasan`.

## Control Flow

`sdhci_pci_probe()` reads PCI slot count and first BAR, enables the PCI device, allocates `sdhci_pci_chip`, copies fixup quirk/runtime-PM policy, invokes an optional chip-level probe, and then calls `sdhci_pci_probe_slot()` for each slot. Each slot probe validates the BAR/interface, allocates an SDHCI host with optional private fixup storage, maps MMIO with pcim helpers, invokes optional slot-level probe, configures wake/card-detect capabilities, optionally applies a DMI-provided GPIO lookup table, and either calls a fixup `add_host()` or `sdhci_add_host()`.

Removal forbids runtime PM when needed and removes each slot. Slot removal detects dead hardware by reading interrupt status, then calls fixup remove hooks or `sdhci_remove_host()`.

PM entry points delegate to fixup-specific suspend/resume/runtime hooks when present; otherwise they iterate all slots through generic SDHCI suspend/resume helpers. CQHCI variants suspend/resume CQHCI around SDHCI host PM. Runtime PM uses a 50 ms autosuspend delay and keeps the parent active until MMC scanning.

## Dependencies

The driver depends on PCI core APIs, SDHCI/MMC core, DMA mapping, GPIO descriptor lookup, DMI, ACPI, debugfs, PM runtime and PM QoS, CQHCI, SDHCI UHS2 support, and numerous vendor-specific register definitions from `sdhci-pci.h` and included headers. Some Intel code conditionally uses IOSF mailbox support.

## Integration Points

The file is the integration hub for PCI SDHCI. It exports helper functions used by fixup files (`sdhci_pci_enable_dma()`, `sdhci_pci_uhs2_add_host()`, `sdhci_pci_uhs2_remove_host()`) and consumes fixups from other compilation units. Intel paths integrate with ACPI DSM methods for voltage switching, drive strength, maximum frequency, and D3 retune policy. CQHCI setup for Intel GLK-like eMMC maps CQHCI at `host->ioaddr + 0x200`. GPIO card detect can be overridden with DMI-provided lookup tables.

## Risks

This file has high regression risk because many unrelated PCI devices share the probe and PM skeleton. Fixup hooks can alter slot count, quirks, ops, host registration, and PM behavior, so ordering matters. Runtime PM retune policy is device-specific and can affect data integrity after D3 transitions. Card-detect GPIO fallback paths must clean up temporary lookup tables correctly. Vendor quirks often encode board-specific DMI exceptions, such as broken CQHCI or HS400 enhanced strobe, and missing exceptions can cause hard-to-reproduce failures. Multi-slot probe error unwinding must remove already registered slots without touching uninitialized entries.

## Test/Build Signals

Build coverage requires SDHCI PCI, MMC, PCI, DMA mapping, PM, and whichever optional vendor paths are configured (ACPI, DMI, debugfs, CQHCI, UHS2, IOSF, GPIO). Runtime validation should include a generic PCI SDHCI card reader, Intel eMMC/SD/SDIO variants, GLK/CNP/JSL CQHCI paths, runtime suspend/resume with retuning, card-detect GPIO overrides, AMD HS200 tuning, and dead-device removal. Useful log signals include PCI probe IDs, slot count/BAR validation, DMA warning paths, CQE initialization failures, LTR debugfs values, and retune messages after runtime resume.
