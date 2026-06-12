# Research: sources/linux/arch/powerpc/include/asm/nvram.h

## Purpose
Defines the PowerPC NVRAM partition and error-log interface used by pSeries and PowerMac code to store persistent logs and OS-managed partitions.

## Important APIs/data structures
- `struct err_log_info`, `struct nvram_os_partition`, and packed `struct oops_log_info` define persistent on-media metadata.
- `OOPS_HDR_VERSION` distinguishes the newer oops header format.
- APIs cover scanning, creating, removing, sizing, finding, reading, and writing partitions, along with pSeries error-log helpers and PowerMac XPRAM accessors.
- `mmio_nvram_init()` is either declared or stubbed to `-ENODEV`.

## Control flow
Platform init scans NVRAM partitions, initializes OS and oops partitions, and optional pSeries/MMIO backends. Read/write helpers then operate on `nvram_os_partition` descriptors and carry error-type/count metadata with payloads.

## Dependencies
Includes Linux types, errno, list helpers, and the UAPI NVRAM definitions. Some interfaces are gated by `CONFIG_PPC_PSERIES` or `CONFIG_MMIO_NVRAM`.

## Integration points
Used by persistent error logging, RTAS/pSeries boot support, and PowerMac firmware storage access.

## Risks
These interfaces describe persistent storage layouts. Changing struct shape or header-version rules incorrectly can strand old logs or corrupt partition parsing.

## Test/build signals
Signals include platform-specific builds for pSeries and PowerMac, plus runtime log read/write and partition scan/create/remove coverage.
