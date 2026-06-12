# Research: sources/linux/include/linux/lcm.h

## Purpose
`lcm.h` declares least-common-multiple helpers for unsigned long values.

## Important APIs/Data Structures
The exported functions are `lcm(unsigned long a, unsigned long b)` and `lcm_not_zero(unsigned long a, unsigned long b)`. Both are marked `__attribute_const__`, indicating results depend only on inputs and the functions have no observable side effects.

## Control Flow
There is no local implementation in this header. Callers include it to compute an LCM through the implementation provided elsewhere. The `lcm_not_zero` variant signals a contract specialized for non-zero handling.

## Dependencies
The header includes `linux/compiler.h` for the const-function attribute macro environment.

## Integration Points
Generic kernel code can use these declarations for alignment, timing, period, or divisor calculations that need an LCM.

## Risks
LCM computations can overflow `unsigned long` depending on implementation and caller inputs. Callers must understand zero-input behavior and choose `lcm_not_zero()` only when its preconditions match.

## Test/Build Signals
Compile coverage comes from generic math users. Runtime or unit-test signals should cover zero inputs, equal values, co-prime values, shared factors, and values near overflow boundaries.
