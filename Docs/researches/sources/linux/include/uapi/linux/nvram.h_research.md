# Research: sources/linux/include/uapi/linux/nvram.h

## Purpose
This header defines the small `/dev/nvram` ioctl ABI and offset helper macros used to initialize or recalculate checksum state for system NVRAM.

## Important APIs/Data Structures
`NVRAM_INIT` initializes NVRAM and sets the checksum. `NVRAM_SETCKS` recalculates the checksum. `NVRAM_FIRST_BYTE` identifies the first NVRAM byte exposed for current systems, and `NVRAM_OFFSET(x)` converts an absolute byte position to the offset expected by NVRAM functions.

## Control Flow
Userspace opens `/dev/nvram` and may issue `NVRAM_INIT` or `NVRAM_SETCKS` ioctls. For data access routines that take NVRAM offsets, callers convert absolute positions with `NVRAM_OFFSET`.

## Dependencies
The header includes `<linux/ioctl.h>`. It defines no structs and has no external type dependencies.

## Integration Points
The ABI integrates with the generic NVRAM character device and legacy platform NVRAM tools. It is a low-level maintenance interface rather than a structured configuration API.

## Risks
NVRAM initialization and checksum recalculation can alter persistent platform data. The offset macro assumes the header's fixed first-byte convention and should not be applied twice. Callers must distinguish offsets from absolute addresses.

## Test/Build Signals
Build checks only need ioctl macro availability. Runtime testing should be conservative, often limited to dry-run-capable tooling or controlled systems, because initialization and checksum updates can affect persistent firmware-visible state.
