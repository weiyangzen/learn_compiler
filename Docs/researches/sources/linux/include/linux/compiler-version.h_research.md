# Research: sources/linux/include/linux/compiler-version.h

## Purpose
Creates a small generated-configuration inclusion point for compiler-affecting build features. It imports generated headers for GCC plugins, randstruct layout hashing, and integer wrap instrumentation when those features are enabled.

## Important APIs/Data Structures
The header exposes no runtime APIs or structs. Its meaningful interface is conditional inclusion of `<generated/gcc-plugins.h>`, `<generated/randstruct_hash.h>`, and `<generated/integer-wrap.h>` behind `GCC_PLUGINS`, `RANDSTRUCT`, and `INTEGER_WRAP`.

## Control Flow
There is no runtime flow. During preprocessing, enabled feature macros pull in generated configuration that can alter later compiler attributes, plugin behavior, or hardening metadata.

## Dependencies
The file depends on generated build artifacts being present when the matching feature macro is defined. It also uses a re-inclusion guard that intentionally emits an error if included more than once.

## Integration Points
This header sits early in the compiler abstraction path and feeds hardening features that affect structure randomization, GCC plugin availability, and integer wrapping behavior across the kernel build.

## Risks
Missing generated headers break the build early. Because these generated files can influence ABI/layout or compiler instrumentation, stale generated content may cause mismatches between configured hardening policy and compiled objects.

## Test/Build Signals
Builds with `GCC_PLUGINS`, `RANDSTRUCT`, and `INTEGER_WRAP` independently and together validate the conditional includes. A normal build should include this header once; duplicate inclusion should trigger the guard error.
