# Research: sources/linux/tools/arch/sparc/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI header defines SPARC userspace `long` width based on whether the build targets 64-bit SPARC.

## Important APIs/Data Structures
- If `__sparc__` and `__arch64__` are defined, sets `__BITS_PER_LONG 64`.
- Otherwise sets `__BITS_PER_LONG 32`.
- Includes `<asm-generic/bitsperlong.h>`.

## Control Flow
There is no runtime flow. Target macros select the ABI width at preprocessing time.

## Dependencies
It depends on generic bits-per-long definitions. The include guard name uses `__ASM_ALPHA_BITSPERLONG_H`, which is unusual but functions as the guard in this file.

## Integration Points
SPARC UAPI layouts, syscall tooling, and perf decoders use this width selection.

## Risks
Incorrect target macros produce wrong ABI widths. The atypical guard name could conflict if an Alpha bitsperlong header is included in the same preprocessing unit through unusual include paths.

## Test/Build Signals
Successful SPARC32 and SPARC64 preprocessing with expected widths is the main signal.
