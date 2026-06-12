# Research: sources/linux/drivers/net/arcnet/com90xx.c

## Purpose
ARCnet COM90xx driver for cards using memory-mapped packet buffers. It performs staged legacy hardware probing across possible I/O ports and shared-memory windows, matches ports to memory windows, registers discovered ARCnet netdevs, and supplies memory-mapped hardware callbacks.

## Important APIs/data structures
Key routines are `com90xx_probe()`, `check_mirror()`, `com90xx_found()`, `com90xx_reset()`, `com90xx_command()`, `com90xx_status()`, `com90xx_setmask()`, `com90xx_copy_to_card()`, and `com90xx_copy_from_card()`. Static state includes `cards[16]`, `numcards`, module parameters `io`, `irq`, `shmem`, and `device`, and constants `ARCNET_TOTAL_SIZE`, `BUFFER_SIZE`, and `MIRROR_SIZE`.

## Control flow
`com90xx_probe()` builds candidate I/O port and shared-memory lists from module parameters or legacy ranges. Stage 1 reserves candidate ports, rejects empty status, and resets possible cards. Stage 2 waits for reset completion. Stage 3 reserves and maps candidate shared memory, checks the ARCnet signature byte, verifies writeability, and removes mirrors by temporarily changing the signature. Stage 5 validates port status, clears reset, optionally probes IRQ, resets the card, and finds the shared-memory candidate whose signature returns. `com90xx_found()` then allocates the netdev, expands the memory range across mirrors, reserves memory and IRQ, maps the full memory window, reads the station ID, registers the netdev, and records it in `cards[]`. Exit iterates registered cards and releases netdev, IRQ, I/O region, ioremap, and memory region resources.

## Dependencies
The file depends on Linux module/init, IRQ, I/O port, memory-region, ioremap, delay, netdevice, and slab APIs. ARCnet behavior comes from `arcdevice.h`, while COM9026 register offsets come from `com9026.h`.

## Integration points
The driver integrates with the ARCnet core by filling `lp->hw` callbacks for command, status, interrupt mask, reset, and memory-copy operations. Module and boot-time setup paths expose `io`, `irq`, `shmem`, and `device` configuration. Netdev registration makes each detected card visible to the networking stack, while `cards[]` provides module-exit cleanup inventory.

## Risks
The legacy autoprobe touches broad I/O and physical memory ranges and must carefully release rejected candidates. The mirror-detection logic relies on `TESTvalue` reads and temporary writes, so ordering mistakes can misidentify memory windows. Only up to 16 cards are tracked. IRQ autoprobe can fail, and reset delays are required to avoid reading unstable status. Failure paths in `com90xx_found()` collapse to `-EIO` after several distinct resource failures.

## Test/build signals
Build signals include `MODULE_DESCRIPTION("ARCnet COM90xx normal chipset driver")`, `MODULE_LICENSE("GPL")`, `module_init(com90xx_init)`, and `module_exit(com90xx_exit)`. Runtime validation consists of staged probe logging, signature-byte checks, mirror checks, IRQ acquisition, ioremap success, and `register_netdev()` success. There are no in-file unit tests.
