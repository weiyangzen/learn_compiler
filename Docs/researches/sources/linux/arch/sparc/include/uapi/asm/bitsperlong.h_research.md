# Research: sources/linux/arch/sparc/include/uapi/asm/bitsperlong.h

## Purpose
Selects 32-bit versus 64-bit `__BITS_PER_LONG` for SPARC userspace builds.

## Important APIs/Data Structures
- Defines `__BITS_PER_LONG` as 64 for `__sparc__` + `__arch64__`, otherwise 32, then includes `<asm-generic/bitsperlong.h>`.

## Control Flow
Preprocessor-only selection based on the userspace compilation ABI.

## Dependencies
Depends on architecture macros and the generic bits-per-long definitions.

## Integration Points
Affects libc headers and any userspace code that depends on word size when compiling against exported SPARC headers.

## Risks
Low complexity but high ABI importance. A wrong value would cascade into structure sizing and userspace/kernel interface mismatches. The stale guard name mentioning Alpha is cosmetic, not behavioral.

## Test/Build Signals
Build signal is consistent preprocessing under 32-bit and 64-bit SPARC user builds.
