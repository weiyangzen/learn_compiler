# Research: sources/linux/drivers/pci/controller/pci-loongson.c

## Purpose

`pci-loongson.c` implements Loongson PCI host-controller support for both Device Tree and ACPI/ECAM environments. It provides Loongson-specific config-space mapping, platform data for LS2K, LS7A, and RS780E variants, and a collection of PCI quirks for class codes, non-compliant BARs, MRRS limits, interrupt pins, and MSI enablement.

## Important APIs and Data Structures

- Device ID macros identify Loongson root ports and internal devices that need fixups.
- `FLAG_CFG0`, `FLAG_CFG1`, `FLAG_DEV_FIX`, and `FLAG_DEV_HIDDEN` describe available config-space mechanisms and enumeration restrictions.
- `struct loongson_pci_data` stores variant flags and the selected `struct pci_ops`.
- `struct loongson_pci` stores CFG0/CFG1 MMIO bases, platform device pointer, and variant data.
- PCI fixup callbacks include `bridge_class_quirk()`, `system_bus_quirk()`, `loongson_set_min_mrrs_quirk()`, `loongson_mrrs_quirk()`, `loongson_pci_pin_quirk()`, and `loongson_pci_msi_quirk()`.
- `cfg0_map()` and `cfg1_map()` compute Loongson-specific config-space MMIO addresses.
- `pci_loongson_map_bus()` is the main mapping hook used by generic PCI config read/write functions.
- `loongson_pci_ops` supports byte/word/dword config access, while `loongson_pci_ops32` restricts access to 32-bit config operations for RS780/SR5690.
- `loongson_pci_ecam_ops` exports ACPI ECAM initialization and config ops when `CONFIG_ACPI` is enabled.

## Control Flow

PCI fixups run as part of normal PCI enumeration. Early fixups correct LS7A bridge class codes, mark selected system devices as having always-on/non-compliant MMIO BARs, and set `bridge->no_inc_mrrs` for Loongson root ports. On MIPS, `loongson_set_min_mrrs_quirk()` walks upstream bridges and forces endpoints under matching Loongson ports down to a 256-byte MRRS if needed. Final fixups derive INTx pins for selected LS7A devices and force-enable MSI on LS7A port 5 when it appears as a host bridge.

For Device Tree, `loongson_pci_probe()` allocates a PCI host bridge, obtains match data, maps CFG0 resource 0 when requested, maps optional CFG1 resource 1 when requested, stores private state in `bridge->sysdata`, installs the variant `pci_ops`, sets `bridge->map_irq` to `loongson_map_irq()`, and calls `pci_host_probe()`.

Config-space mapping begins in `pci_loongson_map_bus()`. It optionally hides impossible root-bus functions with `pdev_may_exist()`, limits non-root buses to device 0 when `FLAG_DEV_FIX` is set, uses CFG0 for standard 256-byte config space if available, and falls back to CFG1 for extended 4 KiB config space. If neither mapping supports the requested offset, it returns `NULL`.

Interrupt mapping under Device Tree first tries `of_irq_parse_and_map_pci()`. If that fails, it falls back to the legacy `PCI_INTERRUPT_LINE` register for i8259-style systems and rejects values above 15.

For ACPI, `loongson_pci_ecam_init()` allocates private state for a `pci_config_window`, marks CFG1 plus hidden-device filtering, adjusts the CFG1 base relative to the bus start, and stores it in `cfg->priv`. `loongson_pci_ecam_ops` then routes ECAM access through the same `pci_loongson_map_bus()` mapping policy.

## Dependencies

The driver depends on PCI core fixup infrastructure, generic PCI config access helpers, Device Tree platform resources, OF PCI IRQ mapping, ACPI PCI ECAM support, and Loongson PCI IDs. It includes `../pci.h` for PCI controller integration.

## Integration Points

- Device Tree compatibles are `loongson,ls2k-pci`, `loongson,ls7a-pci`, and `loongson,rs780e-pci`.
- `builtin_platform_driver(loongson_pci_driver)` registers the DT host controller path when `CONFIG_OF` is enabled.
- `loongson_pci_ecam_ops` provides an ACPI ECAM entry point for firmware-described host bridges.
- PCI fixups integrate globally through `DECLARE_PCI_FIXUP_EARLY`, `DECLARE_PCI_FIXUP_ENABLE`, and `DECLARE_PCI_FIXUP_FINAL`.
- `bridge->map_irq` integrates Loongson-specific IRQ fallback behavior into generic PCI probing.

## Risks

- Hidden-device filtering assumes root-bus devices 9 through 20 have no functions above zero; incorrect assumptions could hide real hardware or avoid necessary config reads.
- `FLAG_DEV_FIX` limits downstream device enumeration to device 0 on non-root buses; this matches known topology constraints but is a broad policy.
- CFG0 only handles standard config space; extended access depends on CFG1 being present and mapped.
- RS780/SR5690 require 32-bit config accesses; using generic byte/word access would be unsafe, hence the separate ops.
- The MSI quirk directly enables MSI on one host bridge device and assumes `dev->msi_cap` is valid after class filtering.
- MIPS MRRS limiting depends on walking upstream bridges and matching Loongson IDs; missing a bridge ID could leave unsafe read request sizes.

## Test and Build Signals

- Build coverage should include `CONFIG_OF` for the platform driver and `CONFIG_ACPI` for `loongson_pci_ecam_ops`; MIPS builds additionally compile the MRRS enable fixup.
- DT probe success depends on correct CFG0/CFG1 resources matching variant flags.
- Enumeration should show corrected class codes for LS7A PCIe ports and no spurious devices/functions in hidden ranges.
- IRQ tests should cover both OF interrupt mapping and legacy `PCI_INTERRUPT_LINE` fallback.
- MRRS behavior can be checked with `lspci -vv` on devices behind Loongson root ports, especially on MIPS firmware that does not configure MRRS safely.
