# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/atomic_lock_free.h

## Purpose
`atomic_lock_free.h` defines the standard lock-free status macros for atomic specializations in the C++03 libc++ header set.

## Important APIs/Data Structures
Macros include `ATOMIC_BOOL_LOCK_FREE`, character and integer lock-free macros, pointer lock-free macros, and optionally `ATOMIC_CHAR8_T_LOCK_FREE`/wide-character variants based on feature macros. Values come from compiler-provided `__GCC_ATOMIC_*_LOCK_FREE` constants.

## Control Flow
There is no runtime flow. The preprocessor maps each standard macro to the matching compiler lock-free classification.

## Dependencies
It depends on libc++ config and compiler atomic lock-free predefined macros.

## Integration Points
The header is included by `<atomic>` and `aliases.h` so users can query compile-time lock-free guarantees for standard atomic categories.

## Risks
Macro values are target- and compiler-dependent and may differ from runtime `is_lock_free` for some object sizes or alignments. Feature-gated character macros must match the visible atomic aliases.

## Test/Build Signals
Build signals are successful preprocessing on supported compilers. Test signals include macro presence, expected values in {0,1,2}, and feature-gated macros appearing only when the corresponding character type is enabled.
