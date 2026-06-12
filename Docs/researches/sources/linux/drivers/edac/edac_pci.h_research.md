# Research: sources/linux/drivers/edac/edac_pci.h

## Purpose
This header defines the public EDAC PCI controller abstraction and helper APIs. It is the contract between the EDAC PCI core and individual drivers that want PCI parity reporting, controller registration, or sysfs exposure.

## Important APIs/Data Structures
- `struct edac_pci_counter`: atomic parity and non-parity event counters.
- `struct edac_pci_ctl_info`: the core controller object with list linkage, `pci_idx`, `op_state`, delayed work, callback pointer, device metadata, private data pointer, event counters, and embedded kobject.
- Bitfield write helpers: `pci_write_bits8()`, `pci_write_bits16()`, and `pci_write_bits32()` wrap PCI config writes with read-modify-write masking.
- External API surface: `edac_pci_alloc/free_ctl_info`, `edac_pci_add/del_device`, generic control creation/release, and sysfs creation/removal.

## Control Flow
As a header, it mainly defines the lifecycle shape:
1. Allocate an `edac_pci_ctl_info`.
2. Fill callbacks and identity fields.
3. Register with `edac_pci_add_device()`.
4. Optionally receive polling callbacks.
5. Remove with `edac_pci_del_device()` and release/free through the sysfs-controlled lifetime path.

## Dependencies
- Linux device, PCI, kobject, list, workqueue, and EDAC core headers.
- Conditional structure content is available only under `CONFIG_PCI`; the inline config-write helpers also rely on PCI support.

## Integration Points
- Consumed by `edac_pci.c` and `edac_pci_sysfs.c`.
- Included indirectly by the internal EDAC module header and by chip-specific EDAC drivers.
- Encodes how generic PCI parity reporting is surfaced to platform-specific drivers.

## Risks
- The embedded kobject means users must respect kobject lifetime rules rather than treating the struct as a simple `kfree()` object.
- The masking helpers can accidentally preserve or clear the wrong PCI bits if callers pass incorrect masks.
- The abstraction assumes one callback signature for polling drivers, which constrains custom behavior.

## Test/Build Signals
- `CONFIG_PCI` is the key build gate.
- Function comments define expected ownership and lifecycle, which are the main validation signal in this header.
- The presence of exported helper APIs indicates downstream module reuse rather than standalone execution.
