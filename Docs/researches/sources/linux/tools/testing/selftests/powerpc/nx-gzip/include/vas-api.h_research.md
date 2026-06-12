# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/include/vas-api.h

## Purpose
Provides the VAS ioctl ABI subset used by NX-GZIP tests to open a transmit window.

## Important APIs/Data Structures
Defines `VAS_MAGIC`, `VAS_TX_WIN_OPEN`, `VAS_TX_WIN_FLAG_QOS_CREDIT`, and `struct vas_tx_win_open_attr` with version, VAS id, reserved, and flags fields.

## Control Flow
`gzip_vas.c` fills the attribute structure, passes it to `ioctl(fd, VAS_TX_WIN_OPEN, ...)`, then mmaps the resulting device window for copy/paste submission.

## Dependencies
Includes `<linux/types.h>` and `<asm/ioctl.h>`.

## Integration Points
Shared by NX-GZIP transport code and mirrors the MCE test header, keeping the tests self-contained with respect to VAS definitions.

## Risks
ABI mismatch with the running kernel is the main risk. The header covers only the needed ioctl and may need updates if the kernel interface changes.

## Test/Build Signals
Successful transmit-window open in `gzip_vas.c` is the runtime signal that the definition is compatible.
