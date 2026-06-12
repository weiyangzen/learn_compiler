# Research: sources/linux/scripts/dtc/libfdt/libfdt_env.h

## Purpose
`libfdt_env.h` defines libfdt's small portability environment: standard type includes, sparse annotations, FDT-endian integer typedefs, and endian conversion helpers.

## Important APIs/Data Structures
- Typedefs `fdt16_t`, `fdt32_t`, and `fdt64_t` represent big-endian FDT fields with optional sparse bitwise annotations.
- `fdt16_to_cpu()`, `cpu_to_fdt16()`, `fdt32_to_cpu()`, `cpu_to_fdt32()`, `fdt64_to_cpu()`, and `cpu_to_fdt64()` perform byte-order conversion.
- `FDT_FORCE` and `FDT_BITWISE` expand to sparse attributes under `__CHECKER__`.

## Control Flow
The conversion helpers are static inline functions. They use byte extraction macros to build big-endian values regardless of host endianness, then cast through the sparse annotation types.

## Dependencies
- Includes C standard headers for booleans, sizes, fixed-width integers, allocation, string operations, and integer limits.
- Does not depend on the rest of libfdt, making it the bottom of the libfdt include stack.

## Integration Points
- Included by `libfdt.h` and every libfdt implementation file.
- Supplies the field types used by `fdt.h` structures and the conversion functions used by both dtc and libfdt.
- Sparse annotations help catch accidental native-endian use in checked builds.

## Risks
- Endian conversion correctness is fundamental; a bug here corrupts every multi-byte field.
- These helpers assume ordinary byte-addressable integer representations.
- The typedef annotations are compile-time only; runtime code still needs explicit conversions at every boundary.

## Test/Build Signals
- Build signal: compiles in normal C and sparse-checking modes.
- Functional signal: round-tripping representative 16-, 32-, and 64-bit values through CPU-to-FDT and FDT-to-CPU returns the original native value.
- Portability signal: big- and little-endian hosts produce the same serialized byte order.
