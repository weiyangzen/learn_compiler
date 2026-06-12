# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/api.h

## Purpose
Declares the CN20K-specific RVU Admin Function API surface for mailbox setup, mailbox memory discovery, interrupt registration, interrupt enable/disable, and cleanup.

## Important APIs/Data Structures
- `struct ng_rvu` stores CN20K extension state: mailbox ops and qmem-backed PF/VF mailbox memory.
- `cn20k_rvu_mbox_init()` initializes CN20K mailbox sizing and memory.
- `cn20k_rvu_get_mbox_regions()` returns per-device mailbox virtual addresses.
- `cn20k_free_mbox_memory()` releases qmem mailbox allocations.
- `cn20k_register_afpf_mbox_intr()` and `cn20k_register_afvf_mbox_intr()` register mailbox IRQ handlers.
- `cn20k_rvu_enable_mbox_intr()`, `cn20k_rvu_enable_afvf_intr()`, `cn20k_rvu_disable_afvf_intr()`, and `cn20k_rvu_unregister_interrupts()` manage interrupt masks.
- `cn20k_mbox_setup()` is declared for mailbox object setup.

## Control Flow
The generic RVU AF code calls these helpers when running on CN20K. Initialization stores CN20K mailbox operations, configures mailbox region sizes, allocates memory, registers interrupts, and enables relevant PF/VF interrupt sources.

## Dependencies
Includes `../rvu.h` and relies on RVU core types such as `struct rvu`, `struct qmem`, `struct mbox_ops`, `struct otx2_mbox`, and `struct pci_dev`.

## Integration Points
This header connects `cn20k/mbox_init.c` to the broader AF code. `struct ng_rvu` is embedded or referenced from `struct rvu` to carry CN20K-only mailbox state.

## Risks
- Callers must gate these APIs by `is_cn20k()` where implementations do not already return early.
- Mailbox memory pointers must be allocated before region lookup and freed after interrupts are disabled.
- The declared `cn20k_mbox_setup()` needs an implementation elsewhere in the CN20K mailbox path.

## Test/Build Signals
Build/link validation confirms prototypes match implementations. Runtime signals include CN20K AF probe, mailbox memory allocation, successful PF/VF mailbox IRQ registration, mailbox message delivery, and clean cleanup during driver unload.
