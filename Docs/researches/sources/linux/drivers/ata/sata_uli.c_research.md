# Research: sources/linux/drivers/ata/sata_uli.c

## Purpose

`sata_uli.c` provides libata support for several ULi SATA controllers. It is a relatively thin PCI wrapper whose main responsibilities are computing SCR locations in PCI config space, handling the special four-port 5287 layout, and stitching standard SFF/BMDMA setup into libata.

## Important APIs And Data Structures

- `struct uli_priv` stores the base PCI config-space SCR address for each possible port.
- `uli_ops` inherits generic BMDMA behavior, overrides SCR access, and explicitly disables hardreset with `ATA_OP_NULL`.
- `get_scr_cfg_addr()`, `uli_scr_cfg_read()`, and `uli_scr_cfg_write()` abstract the controllers' config-space SCR access model.
- `uli_init_one()` handles board-specific port counts and the nonstandard address setup for ports 2 and 3 on the 5287.

## Control Flow

1. `uli_init_one()` enables the PCI device, selects the number of ports from the PCI ID, allocates the libata host, and allocates `struct uli_priv`.
2. `ata_pci_sff_init_host()` initializes the first two standard SFF ports, and `ata_pci_bmdma_init()` adds BMDMA setup.
3. For the four-port 5287, the driver manually assigns command/control/BMDMA addresses for ports 2 and 3 and fills their SCR config-space base addresses.
4. For all variants, SCR reads and writes from libata EH go through `uli_scr_read()` and `uli_scr_write()`, which in turn read/write PCI config space.
5. The host is activated with generic `ata_bmdma_interrupt`.

## Dependencies

- Depends on PCI and standard libata SFF/BMDMA helper functions.
- Uses only PCI config space for SCR access instead of normal MMIO SCR windows.
- Shares generic ATA translation and error handling with libata core.

## Integration Points

- PCI IDs select between 2-port and 4-port host layouts.
- The 5287 exposes additional ports through manually constructed I/O address mappings rather than the more standard first-two-port layout, making this driver's setup code the key integration point.
- Upper libata code sees a normal SATA/BMDMA host even though SCR access is config-space based.

## Risks

- Port 2/3 setup on the 5287 is hand-wired and easy to regress because it relies on exact BAR offsets and descriptors.
- Hard reset is explicitly unsupported here; recovery relies on generic mechanisms not requiring controller hardreset support.
- The inline comment on `SCR_CONTROL=2` shows this file is maintaining low-level assumptions directly in code, so careless cleanup could remove context needed by maintainers.

## Test/Build Signals

- Built as the ULi PCI SATA driver in `drivers/ata`.
- Validation should include two-port and four-port devices, plus EH paths that exercise config-space SCR access.
- Useful runtime signals are correct port enumeration and successful DMA I/O on the extra 5287 ports.
