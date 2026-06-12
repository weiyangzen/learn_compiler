# Research: sources/linux/include/linux/mtd/onenand.h

## Purpose
Defines the OneNAND chip object, buffer RAM tracking, feature flags, manufacturer IDs, scan/release APIs, and platform data.

## Important APIs/data structures
`struct onenand_chip` stores base address, read/write/buffer callbacks, command/wait/lock hooks, geometry, buffer RAM state, page/OOB buffers, state, locking, erase/OTP metadata, manufacturer/version, and private data. `struct onenand_bufferram` tracks BufferRAM block/page validity. APIs include `onenand_scan()`, `onenand_release()`, `onenand_bbt_read_oob()`, and `flexonenand_region()`. Macros select current/next BufferRAM, test Flex-OneNAND/DDP/MLC/2-plane/cache-program/NOP/4KB-page capabilities, and define feature flags.

Local declaration scan: 34 macros, 9 struct declarations, 0 enum declarations. Notable declarations include structs `onenand_bufferram`, `onenand_chip`, `onenand_bufferram`, `completion`, `onenand_manufacturers`, `mtd_oob_ops`.

## Control flow
A platform driver fills `mtd->priv` with `struct onenand_chip`, runs `onenand_scan()`, then OneNAND operations use command, wait, BufferRAM, and ECC/status callbacks to service MTD operations. Release tears down allocated buffers and registration state.

## Dependencies
Includes `linux/mtd/flashchip.h`, `linux/mtd/onenand_regs.h`, and `linux/mtd/bbm.h`; platform data references `struct mtd_partition`. Direct include scan: `<linux/spinlock.h>`, `<linux/completion.h>`, `<linux/mtd/flashchip.h>`, `<linux/mtd/onenand_regs.h>`, `<linux/mtd/bbm.h>`.

## Integration points
Provides the OneNAND-specific lower layer below MTD core and above memory-mapped controller/platform drivers.

## Risks
BufferRAM cache state must match the chip-selected page or stale data can be returned. Feature tests depend on manufacturer/device IDs and option flags. Flex-OneNAND region handling changes erase geometry and partition assumptions.

## Test/build signals
Build signals are OneNAND core and platform drivers. Runtime signals include successful scan, ID/manufacturer detection, BufferRAM switching, OOB/BBT reads, erase/program/read, and release without leaks.
