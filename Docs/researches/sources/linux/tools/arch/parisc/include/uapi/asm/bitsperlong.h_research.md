# Research: sources/linux/tools/arch/parisc/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI header defines PA-RISC userspace long width and shift constants for 32-bit and 64-bit ABIs.

## Important APIs/Data Structures
- Under `__LP64__`, defines `__BITS_PER_LONG 64` and `SHIFT_PER_LONG 6`.
- Otherwise defines `__BITS_PER_LONG 32` and `SHIFT_PER_LONG 5`.
- Includes `<asm-generic/bitsperlong.h>`.

## Control Flow
There is no runtime flow. The ABI branch is selected by the compiler-defined `__LP64__` macro.

## Dependencies
It depends on generic bits-per-long definitions.

## Integration Points
PA-RISC UAPI structure layout, syscall tooling, and perf decoding use these word-size constants.

## Risks
Wrong `__LP64__` context produces incorrect ABI widths. `SHIFT_PER_LONG` is architecture-specific and must match the selected width.

## Test/Build Signals
Successful PA-RISC 32-bit and 64-bit preprocessing with expected width and shift values is the main signal.
