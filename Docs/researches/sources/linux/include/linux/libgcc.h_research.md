# Research: sources/linux/include/linux/libgcc.h

## Purpose
`libgcc.h` declares kernel-provided compiler runtime helpers for 64-bit arithmetic operations that some architectures or compiler modes cannot emit inline.

## Important APIs/Data Structures
`word_type` is an integer type with machine word mode. `struct DWstruct` splits a 64-bit value into high/low words, with field order selected by CPU endianness. `DWunion` overlays that split representation with `long long`. Declared helpers include `__ashldi3`, `__ashrdi3`, `__cmpdi2`, `__lshrdi3`, `__muldi3`, and `__ucmpdi2`, all marked `notrace`.

## Control Flow
The header has no implementations. Compiler-generated calls or kernel code link against the helper functions. If `CONFIG_HAVE_ARCH_LIBGCC_H` is set, architecture-specific additions are included after the generic declarations.

## Dependencies
It depends on `asm/byteorder.h` for endianness selection and optional `asm/libgcc.h`.

## Integration Points
Low-level arithmetic helper implementations in the kernel lib or architecture code use these declarations. The functions substitute for libgcc routines without linking the external runtime in kernel code.

## Risks
Endianness-specific word ordering must match implementation assumptions. These helpers are often used in low-level contexts, so tracing recursion is avoided with `notrace`. ABI mismatches with compiler-emitted helper signatures would cause link or runtime failures.

## Test/Build Signals
Build signals include 32-bit architectures and configurations that emit 64-bit helper calls. Runtime signals are arithmetic correctness tests for shifts, signed/unsigned comparison, and multiplication across edge cases.
