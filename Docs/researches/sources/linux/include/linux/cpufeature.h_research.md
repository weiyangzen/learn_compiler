# Research: sources/linux/include/linux/cpufeature.h

## Purpose
This header provides generic CPU feature based module auto-probing support. It lets modules bind to architecture-defined CPU features and refuse loading when the required feature is absent.

## Important APIs/data structures
The core macro is `module_cpu_feature_match(feature, initfn)`. It creates a CPU device table entry, exposes it through `MODULE_DEVICE_TABLE(cpu, ...)`, and wraps module initialization with a `cpu_have_feature()` check. The header expects architecture macros such as `cpu_feature()`, `MAX_CPU_FEATURES`, and optional formatting values.

## Control flow
With `CONFIG_GENERIC_CPU_AUTOPROBE`, the macro emits match metadata for udev/module autoloading. At module init time, the generated function checks the requested CPU feature and returns `-ENODEV` if unsupported; otherwise it calls the supplied initializer.

## Dependencies
It includes init support, module device table definitions, and `asm/cpufeature.h` only when generic CPU autoprobe is enabled.

## Integration points
The header integrates architecture feature discovery, module loading, userspace autoload rules, and CPU-specific drivers or accelerators.

## Risks
Feature names are architecture-defined, so invalid feature identifiers fail at compile time. A module using the macro must tolerate no definition when generic autoprobe is disabled. Incorrect feature declarations can either block valid hardware or load unsupported code.

## Test/build signals
Build coverage requires an architecture implementing the expected cpufeature macros with `CONFIG_GENERIC_CPU_AUTOPROBE`. Runtime signals include generated module aliases and `-ENODEV` refusal on systems lacking the feature.
