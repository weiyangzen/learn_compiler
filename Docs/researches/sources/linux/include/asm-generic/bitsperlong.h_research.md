# Research: sources/linux/include/asm-generic/bitsperlong.h

## Purpose
Defines generic `BITS_PER_LONG` and related word-size constants from the configured architecture word width.

## Important APIs/Data Structures
- Macros and aliases: `__ASM_GENERIC_BITS_PER_LONG`, `BITS_PER_LONG`, `BITS_PER_LONG`, `BITS_PER_LONG_LONG`, `small_const_nbits(nbits)`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_64BIT`. Architecture-provided symbols can short-circuit defaults through guards such as `BITS_PER_LONG_LONG`.

## Dependencies
- Includes: `<uapi/asm-generic/bitsperlong.h>`.
- Configuration symbols: `CONFIG_64BIT`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_64BIT`.
