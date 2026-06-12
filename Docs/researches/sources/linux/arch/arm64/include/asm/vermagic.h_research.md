# Research: sources/linux/arch/arm64/include/asm/vermagic.h

## Purpose
- Supplies the ARM64 module vermagic architecture string.

## Important APIs/data structures
- `MODULE_ARCH_VERMAGIC` is fixed to `aarch64`.

## Control flow
- Compile-time only; module build metadata concatenates this string into the final vermagic field.

## Dependencies
- Consumed by the generic module build and load machinery.

## Integration points
- This header is part of the module loader's architecture compatibility check.

## Risks
- Changing the string breaks loader compatibility with existing module build expectations.

## Test/build signals
- Observed when modules are built or loaded; there is no runtime logic in the header itself.
