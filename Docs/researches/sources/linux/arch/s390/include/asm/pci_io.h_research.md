# Research: sources/linux/arch/s390/include/asm/pci_io.h

## Purpose
Builds higher-level zPCI read/write/memcpy helpers on top of the raw PCI load/store instructions, including the synthetic I/O-cookie addressing scheme used by s390.

## Important APIs/data structures
Important pieces are `struct zpci_iomap_entry`, address macros `ZPCI_ADDR`, `ZPCI_IDX`, `ZPCI_OFFSET`, request macro `ZPCI_CREATE_REQ`, typed accessors `zpci_read_u{8,16,32,64}` and `zpci_write_u{8,16,32,64}`, plus bulk helpers `zpci_memcpy_fromio()`, `zpci_memcpy_toio()`, and `zpci_memset_io()`.

## Control flow
The code maps generic I/O addresses onto synthetic zPCI cookies, then repeatedly chooses the largest legal transfer with `zpci_get_max_io_size()` while respecting 4K boundaries and hardware max sizes. Writes larger than 8 bytes take the block-write path; smaller operations use scalar load/store helpers.

## Dependencies
Depends on `asm/pci_insn.h`, dynamic allocation for `zpci_memset_io()`, and `CONFIG_PCI`.

## Integration points
Used by `asm/io.h` to implement generic kernel MMIO APIs on top of zPCI. Drivers calling standard `readl`/`writel`/`memcpy_toio` ultimately land here.

## Risks
The boundary-size logic is architecture-specific and critical: crossing forbidden boundaries or using the wrong scalar width can fault or produce incorrect device transactions. `zpci_memset_io()` also allocates a temporary buffer, which is unusual for an I/O helper and relevant to call-context expectations.

## Test/build signals
Signals come from successful BAR access and bulk MMIO on real zPCI devices, especially transfers that stress boundary splitting and block-write paths.
