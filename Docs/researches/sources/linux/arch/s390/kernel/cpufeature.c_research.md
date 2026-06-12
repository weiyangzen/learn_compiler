# Research: sources/linux/arch/s390/kernel/cpufeature.c

## Purpose
This file provides a small translation layer from generic s390 feature IDs to the concrete mechanism needed to test them at runtime.

## Important APIs/data structures
The central data model is `struct s390_cpu_feature { type, num; }` and the static mapping table `s390_cpu_features[MAX_CPU_FEATURES]`. The exported API is `cpu_have_feature(unsigned int num)`.

## Control flow
`cpu_have_feature()` bounds-checks the requested feature ID, looks up its mapping, and dispatches to one of three backends: `elf_hwcap` bit tests for HWCAP-based features, `test_facility()` for facility bits, or `test_machine_feature()` for machine features. Unknown mappings trigger `WARN_ON_ONCE`.

## Dependencies
It depends on `<linux/cpufeature.h>`, `<linux/export.h>`, `<linux/bug.h>`, and s390 machine and ELF HWCAP headers.

## Integration points
This function is used by modular or generic code that wants a stable s390 feature query API without needing to know whether a given feature is represented as HWCAP, facility, or machine-feature state.

## Risks
The mapping table is the single source of truth here. If a feature is misclassified or omitted, callers get false positives/negatives even though the low-level detection primitives are correct.

## Test/build signals
There are no direct tests. Build confidence comes from successful linkage with the feature constants. Runtime validation is indirect through feature-gated behavior in modules and arch code.
