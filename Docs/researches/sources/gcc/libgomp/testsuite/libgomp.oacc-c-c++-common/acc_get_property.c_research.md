# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc_get_property.c

## Purpose
This OpenACC testcase exercises OpenACC device property query APIs. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `print_device_properties`, `main`. Important runtime/library calls include `acc_get_num_devices`, `printf`, `acc_get_property_string`, `fprintf`, `abort`, `acc_get_property`.

## Control Flow
Helper routines `print_device_properties` factor out reusable checks or kernels before `main` orchestrates the scenario. The program performs a straight-line setup/validation sequence and depends on explicit comparisons instead of framework callbacks.

## Dependencies
Direct source dependencies are `<openacc.h>`, `<stdlib.h>`, `<stdio.h>`, `<string.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled.

## Test/Build Signals
DejaGNU treats this as a runtime test; success means the process exits cleanly without hitting `abort`, `assert`, or `error stop`.
