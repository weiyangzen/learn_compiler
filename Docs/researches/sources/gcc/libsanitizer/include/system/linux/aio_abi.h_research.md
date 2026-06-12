# Research: sources/gcc/libsanitizer/include/system/linux/aio_abi.h

## Purpose
This wrapper backfills missing Linux AIO command constants for older kernel headers so sanitizer code can compile against a broader range of host environments.

## Important APIs/data structures
- It includes `<linux/version.h>` and then `#include_next <linux/aio_abi.h>`.
- For kernel header versions older than 2.6.19, it defines `IOCB_CMD_PREADV` and `IOCB_CMD_PWRITEV`.
- There are no functions or structs in the wrapper itself.

## Control flow
The only flow is preprocessor version gating: include the native header, inspect `LINUX_VERSION_CODE`, and emit fallback macro values when needed.

## Dependencies
Dependencies are the kernel version header and the native Linux AIO ABI header. The wrapper assumes the constant values `7` and `8` match the historical upstream ABI.

## Integration points
It integrates anywhere libsanitizer code wants to reference vectored async-I/O commands without carrying separate compatibility logic.

## Risks
Version-based compatibility code can silently become stale if downstream environments mix unusual header versions and backports. The file also assumes header version is a reliable proxy for ABI availability.

## Test/build signals
The main signal is successful compilation against older Linux headers. There is no runtime behavior in the listed subset, so portability is the key build concern.
