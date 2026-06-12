# Research: sources/linux/arch/um/Kconfig.debug

## Purpose
Debug-only UML configuration fragment that exposes profiling, gcov, and early printk options.

## Important APIs/data structures
Key symbols are `GPROF`, `GCOV`, and `EARLY_PRINTK`; their dependency clauses encode the supported debug combinations, notably excluding `GCOV` with `KCOV` or modules.

## Control flow
Kconfig presents each option independently, gating visibility through `depends on`. Once enabled, later build logic and early console behavior change without this file owning runtime control flow itself.

## Dependencies
Consumed by the UML Kconfig tree and by later compilation/link stages. `EARLY_PRINTK` aligns with early stdout behavior referenced by UML console code.

## Integration points
The file integrates debugging workflows into the UML arch menu rather than into individual drivers, so it affects the whole UML binary.

## Risks
Because the options are build-global, changes here can distort profiling data or make debug instrumentation combinations invalid.

## Test/build signals
Useful signals are presence or absence of the config prompts, successful builds with debug instrumentation, and early boot output to stdout when `EARLY_PRINTK` is enabled.
