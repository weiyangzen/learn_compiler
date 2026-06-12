# Research: sources/linux/tools/arch/s390/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI header defines s390 userspace `long` width as 64 bits for the tools architecture mirror.

## Important APIs/Data Structures
- Defines `__BITS_PER_LONG 64`.
- Includes `<asm-generic/bitsperlong.h>`.

## Control Flow
There is no runtime flow. The header establishes a fixed word size during preprocessing.

## Dependencies
It depends on generic bits-per-long definitions.

## Integration Points
s390 UAPI layouts, syscall tooling, and perf decoding use this constant.

## Risks
This tools header models 64-bit s390. Using it for a mismatched ABI context would produce wrong structure sizing.

## Test/Build Signals
Successful s390 tools preprocessing and `__BITS_PER_LONG == 64` checks are expected.
