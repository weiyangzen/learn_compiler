# Research: sources/linux/tools/verification/rvgen/rvgen/templates/Kconfig

## Purpose
Generic Kconfig template for generated runtime-verification monitors.

## Important APIs/data structures
Provides `config RV_MON_%%MODEL_NAME_UP%%` plus placeholders for monitor class, dependency block, and description.

Observed top-level signals: `config RV_MON_%%MODEL_NAME_UP%%`.

## Control flow
`generator.RVGenerator.fill_kconfig()` replaces model/class/dependency placeholders before writing a monitor-specific `Kconfig`.

## Dependencies
Consumed by rvgen backends unless a backend-specific template overrides it.

## Integration points
Included from the kernel RV monitor Kconfig tree via `source "kernel/trace/rv/monitors/<model>/Kconfig"`.

## Risks
Template syntax must remain valid Kconfig after substitution; missing dependencies can make generated monitors visible when their parent/class support is absent.

## Test/build signals
Inspect generated Kconfig for substituted model name, help text, and no remaining placeholder tokens.
