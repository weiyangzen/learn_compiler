# Research: sources/linux/drivers/sbus/char/flash.c

## Purpose
Provides `/dev/flash` access to OpenBoot PROM flash memory, allowing reads and noncached mmap access for firmware update tools.

## Important APIs/Data Structures
The global `flash` state stores physical read/write bases and sizes plus a busy bit. File operations are `flash_llseek`, `flash_read`, `flash_mmap`, `flash_open`, and `flash_release`; the misc device uses `SBUS_FLASH_MINOR`.

## Control Flow
Probe accepts flash nodes only under `sbus`, `sbi`, or `ebus`, records read and optional separate write resources, logs the ranges, clears busy, and registers the misc device. Open enforces single-user access with `test_and_set_bit`. Read copies bytes from the read physical range using `upa_readb`. Mmap chooses read or write physical space based on VMA flags, sets noncached page protection, and remaps PFNs. Release clears busy.

## Dependencies
Depends on OF platform resources, miscdevice infrastructure, SPARC UPA/MMIO helpers, noncached page remapping, mutex/spinlock protection, and user-copy helpers.

## Integration Points
The OF match binds nodes named `flashprom`. User-space firmware tools can read from `/dev/flash` or mmap the read or write flash aperture depending on permissions and hardware resource layout.

## Risks
Mmap permission selection rejects simultaneous read/write only when read and write bases differ. The size calculation in `flash_mmap` is delicate and must not expose beyond the resource. The driver allows only one opener, so failed release paths could block later users. Write operations are intentionally left to mmap-based device-specific programming sequences.

## Test/Build Signals
Build with `CONFIG_OBP_FLASH`. Runtime tests should verify parent-node gating, misc registration, single-open exclusion, read bounds at EOF, read-only and write-only mmap behavior on split resources, and deregistration on remove.
