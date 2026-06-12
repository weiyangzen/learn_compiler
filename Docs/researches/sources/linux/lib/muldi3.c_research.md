# Research: sources/linux/lib/muldi3.c

## Purpose
This file provides the compiler runtime helper `__muldi3` for 64-bit multiplication on targets that need a libgcc-style software implementation.

## Important APIs/Data Structures
The exported API is `__muldi3(long long u, long long v)`. Internal macros split 32-bit words into high and low 16-bit halves and provide `umul_ppmm` and `__umulsidi3` fallback helpers. `DWunion` comes from `linux/libgcc.h`.

## Control Flow
The multiplication splits operands into word parts, computes partial products, propagates carries, and combines high and low words into a 64-bit result. The public helper is marked `notrace` to avoid tracing recursion hazards in low-level runtime support.

## Dependencies
It depends on `linux/export.h` and `linux/libgcc.h`. Architecture headers may provide optimized `umul_ppmm` or `__umulsidi3`, in which case these fallbacks are not used.

## Integration Points
The symbol is exported as `__muldi3` for compiler-generated references and kernel code linked without libgcc. It is part of low-level arithmetic support.

## Risks
This is foundational code; incorrect carry handling breaks any generated 64-bit multiply on affected architectures. Tracing must not instrument it because tracing code itself may require multiplication.

## Test/Build Signals
There is no listed direct test. Build/link success on architectures requiring `__muldi3` is the main signal, with broader arithmetic tests providing indirect validation.
