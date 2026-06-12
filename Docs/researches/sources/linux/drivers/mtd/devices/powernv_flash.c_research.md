# Research: sources/linux/drivers/mtd/devices/powernv_flash.c

## Purpose
This platform driver exposes PowerNV PNOR flash provided by OPAL firmware as an MTD NOR flash device. Actual read, write, and erase operations are delegated to OPAL asynchronous flash calls.

## Important APIs/Data Structures
- `struct powernv_flash` embeds `mtd_info` and stores the OPAL flash ID.
- `enum flash_op` selects read, write, or erase for the shared async helper.
- `powernv_flash_async_op()` obtains an OPAL async token, issues the selected OPAL operation, waits for completion, translates OPAL return codes, and updates `retlen`.
- MTD callbacks: `powernv_flash_read()`, `powernv_flash_write()`, and `powernv_flash_erase()`.
- `powernv_flash_set_driver_info()` fills MTD geometry from device-tree properties.

## Control Flow
Probe allocates driver state, reads `ibm,opal-id`, reads block size and total size from the OF node, fills MTD callbacks and geometry, and registers the device without static partitions. Each MTD operation calls `powernv_flash_async_op()`, which handles token allocation, OPAL call dispatch, interruptible waits, OPAL_BUSY handling, and token release. Remove unregisters the MTD device.

## Dependencies
- PowerNV OPAL firmware APIs: `opal_flash_read()`, `opal_flash_write()`, `opal_flash_erase()`, and async token helpers.
- OF platform binding compatible with `"ibm,opal-flash"`.
- MTD core and partition infrastructure.

## Integration Points
- Device tree properties `ibm,opal-id`, `ibm,flash-block-size`, and `reg` define the flash target and geometry.
- OPAL performs hardware mutual exclusion; this driver translates OPAL status into Linux MTD behavior.
- Users may partition the registered contiguous MTD through normal MTD mechanisms.

## Risks
- Interruptible waits must still wait for OPAL completion before returning because OPAL may be using the provided buffer.
- OPAL_BUSY is deliberately surfaced to userspace because external firmware activity may have changed flash contents.
- Buffer physical addresses are passed with `__pa()`, so callers must provide memory suitable for OPAL DMA-style access.
- Erase failure only reports the starting address as `fail_addr`.

## Test/Build Signals
- Probe fails if required OF properties are missing.
- Runtime errors log failed OPAL operations except for expected busy cases.
- Successful registration produces an MTD named from the OF node path.
