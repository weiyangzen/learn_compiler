# Research: sources/linux/arch/xtensa/include/uapi/asm/byteorder.h

## Purpose
- Selects the correct userspace byte-order header for little-endian versus big-endian Xtensa builds.

## Important APIs/Data Structures
- Conditional inclusion of `linux/byteorder/little_endian.h` or `linux/byteorder/big_endian.h` keyed by `__XTENSA_EL__` / `__XTENSA_EB__`.

## Control Flow
- Compile-time endianness selection is mandatory; the header emits a hard error if neither endian macro is defined.

## Dependencies
- Depends on the compiler predefining the Xtensa endianness macros.

## Integration Points
- Used by userspace-visible ABI structures and ioctl payloads that need consistent byte-order helpers.

## Risks
- Endian-selection mistakes corrupt every exported structure or constant that relies on host-endian helpers.

## Test/Build Signals
- Build signal is proper header selection in little-endian and big-endian toolchains.
