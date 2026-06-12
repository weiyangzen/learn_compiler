# Research: sources/gcc/libgomp/testsuite/libgomp.fortran/interop-hip.h

## Purpose
This file is part of the libgomp Fortran testsuite and focuses on Fortran OpenMP interop against HIP or CUDA-compatible handles. Its purpose is to expose a small C-side shim, include fragment, or mixed-language program that a Fortran testcase can rely on when validating OpenMP offload or interoperability behavior.

## Important APIs/Data Structures
Primary entry points or helpers are `hipfort`, `main`. Notable directives/constructs include `interop init(target, targetsync, prefer_type("hip") : obj)`, `interop destroy(obj)`. Important runtime/library calls include `hipDeviceGetAttribute`, `hipCtxGetApiVersion`, `hipStreamQuery`, `hipStreamGetFlags`, `omp_get_interop_int`, `omp_get_interop_ptr`, `hipStreamGetDevice`. Key data structures or declarations visible in the file are `enumerator :: hipSuccess`, `enumerator :: hipErrorNotSupported`, `enumerator :: hipDeviceAttributeClockRate`, `enumerator :: hipDeviceAttributeMaxGridDimX`, `enumerator :: cudaDevAttrClockRate`, `enumerator :: cudaDevAttrMaxGridDimX`. The fallback `hipfort` module defines `hipSuccess`, device-attribute enums, and C bindings for HIP/CUDA entry points, while the program body uses OpenMP interop handles such as `omp_interop_kind` and `omp_interop_rc_kind`.

## Control Flow
The file starts by conditionally defining a fallback `hipfort` module, then the `main` program initializes an OpenMP interop object for `target` and `targetsync`. It queries vendor, device, context, and stream properties, cross-checks them through HIP/CUDA APIs, and finally destroys the interop object. Each step fails immediately with `error stop` if any handle translation is inconsistent.

## Dependencies
These files integrate with gfortran-driven tests, so the effective dependency is mixed-language linkage and consistent ABI conventions between Fortran and C/C++. Vendor runtime libraries are part of the dependency surface, so changes in those APIs can affect this test even when libgomp itself is unchanged.

## Integration Points
The file plugs into a larger Fortran testcase, either as a linked helper object, a preprocessed include, or a mixed-language source that exercises Fortran-facing OpenMP runtime services.

## Risks
These tests are intentionally narrow, so they can miss broader semantic regressions that only appear under different schedules, larger data sets, or alternate device plugins. The fallback HIP bindings intentionally paper over gaps in upstream `hipfort`, so divergence between vendor APIs and the fallback declarations is a maintenance hazard.

## Test/Build Signals
The practical success signal is still conventional testsuite behavior: compile the file in its harness configuration and observe that all explicit runtime checks pass.
