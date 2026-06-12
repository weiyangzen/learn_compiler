# Research: sources/linux/arch/arm64/include/uapi/asm/bitsperlong.h

## Purpose
- Publishes the user-visible word-size constant for ARM64, with a special case for compat vDSO builds.

## Important APIs/data structures
- `__BITS_PER_LONG` is `32` only for in-kernel non-AArch64 compat-vDSO builds and `64` otherwise, after which the generic bits-per-long helpers are included.

## Control flow
- The preprocessor picks a word size based on whether the translation unit is kernel-internal compat vDSO code or ordinary native ARM64 code.

## Dependencies
- Depends on `asm-generic/bitsperlong.h` and on toolchain macros such as `__aarch64__`.

## Integration points
- This header keeps shared UAPI and compat-vDSO code compiling with the right word size without forking the whole header stack.

## Risks
- The compat-vDSO exception is easy to miss and is required to prevent native 64-bit assumptions from leaking into 32-bit helper code.

## Test/build signals
- Builds of both native headers and compat vDSO objects are the useful validation signals.
