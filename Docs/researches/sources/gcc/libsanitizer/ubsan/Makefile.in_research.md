# Research: sources/gcc/libsanitizer/ubsan/Makefile.in

## Purpose
Captures the generated automake build rules for UBSan after configuration substitution. It is the concrete build plan consumed by `make` in configured trees.

## Important APIs/Data Structures
- Build/feature gates: `SANITIZER_COMMON_TARGET_DEPENDENT_OBJECTS`, `TSAN_TARGET_DEPENDENT_OBJECTS`.

## Control Flow
Unlike `Makefile.am`, this file expands into full automake machinery: object lists, dependency tracking, libtool link commands, configure-substituted variables, and conditional append logic for optional libraries.

## Dependencies
Important compile/runtime gates: `SANITIZER_COMMON_TARGET_DEPENDENT_OBJECTS`, `TSAN_TARGET_DEPENDENT_OBJECTS`.

## Integration Points
It integrates UBSan with the configured host/target toolchain, libtool, top-level configure variables, and the surrounding GCC/libsanitizer directory structure. It should track `Makefile.am`, but now with fully instantiated build logic.

## Risks
Because it is generated, manual edits are fragile and likely to be overwritten. Still, research value is high because it exposes the exact configured object graph and substituted toolchain knobs used by actual builds.

## Test/Build Signals
The strongest signal is whether configured `make` can compile and link `libubsan.la`. The explicit `am__objects_*`, dependency, and flag expansions here are useful when diagnosing object omission or incorrect conditional linkage.
