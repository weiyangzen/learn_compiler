# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/on_device_arch.h

## Purpose
This header provides reusable definitions for declare-variant based device-architecture detection helper routines. It is not a standalone dg test; instead it centralizes macros, helper routines, or loop templates that listed companion files include to instantiate multiple related cases. In this subset, the header exposes on_device_arch, on_device_arch_nvptx, on_device_arch_gcn so the surrounding tests can vary directives without duplicating the core kernel.

## Important APIs/Data Structures
Defined entry points include `on_device_arch`, `on_device_arch_nvptx`, and `on_device_arch_gcn`. Directive coverage centers on `declare variant` and `target`.

## Control Flow
When this header is included, it emits helper code rather than executing immediately. The generated control flow revolves around on_device_arch, on_device_arch_nvptx, on_device_arch_gcn and macro-controlled OpenMP directives such as declare variant, target. That structure lets companion translation units reuse the same loop body or verification logic while swapping schedules, transforms, or offload wrappers.

## Dependencies
Direct includes are `<omp.h>` and `<gomp-constants.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Architecture-detection helpers depend on correct declare-variant matching inside target regions; host fallback or wrong trait matching would mask device identity.

## Test/Build Signals
The primary signal is return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
