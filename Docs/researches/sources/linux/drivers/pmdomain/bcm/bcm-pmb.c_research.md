# Research: sources/linux/drivers/pmdomain/bcm/bcm-pmb.c

## Purpose
`bcm-pmb.c` implements a generic PM-domain provider for Broadcom PMB/BPCM power-management bus devices, covering PCIe, USB, and SATA domains on supported SoCs.

## Important APIs/Data Structures
`struct bcm_pmb` stores MMIO base, endian mode, spinlock, and onecell data. `struct bcm_pmb_pd_data` describes each domain's name, ID, bus, and BPCM device. `struct bcm_pmb_pm_domain` wraps a `generic_pm_domain` with provider and descriptor pointers.

## Control Flow
Probe maps the PMB resource, initializes locking and endian mode, reads the SoC domain table from match data, sizes the onecell array by maximum domain ID, creates a genpd for each table entry initialized as off, and registers an OF onecell provider. Power-on/off dispatch by domain ID: PCIe uses zone 0, USB powers all zones or the whole device, and SATA has a special zone-on plus BPCM register sequence. Low-level BPCM reads/writes are serialized by spinlock and converted to CPU endianness.

## Dependencies
The driver depends on Broadcom BPCM reset helpers `bpcm_rd()`/`bpcm_wr()`, OF match data, MMIO mapping, endian helpers, spinlocks, generic PM-domain APIs, and dt-binding PMB domain IDs.

## Integration Points
Device-tree compatibles `brcm,bcm4908-pmb` and `brcm,bcm63138-pmb` select domain tables. Consumers reference onecell indexes from `dt-bindings/soc/bcm-pmb.h`.

## Risks
Powering off SATA is unsupported and returns `-EINVAL` through the default off path. PMB register sequences are device-specific; applying USB, PCIe, or SATA behavior to a wrong ID can fail or disturb hardware. The provider initializes all domains as off for Linux accounting regardless of actual boot state. Endianness detection must match the bus register layout.

## Test/Build Signals
Build with `CONFIG_BCM_PMB`. Runtime tests should validate BPCM access serialization, endian conversion, PCIe zone on/off, USB multi-zone on and device off, SATA on sequence, onecell index mapping, and error paths for unsupported IDs.
