# Research: sources/linux/tools/include/linux/module.h

## Purpose
Stubs module parameter and percpu-module address helpers for tools builds.

## Important APIs/data structures
`module_param(name, type, perm)` and `__is_module_percpu_address`.

## Control flow
`module_param` expands to nothing. The percpu address helper always returns false.

## Dependencies
Relies on `bool` from prior included types in consumers; no local include for it.

## Integration points
Allows module-aware kernel-derived code to compile in tools contexts without module infrastructure.

## Risks
No module parameters are registered, and percpu module address detection is disabled.

## Test/build signals
Compile module-annotated sources and ensure callers tolerate false percpu-module checks.
