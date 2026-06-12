# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc_get_property-aux.c

## Purpose
This OpenACC testcase exercises OpenACC device property query APIs. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `expect_device_string_properties`, `expect_device_memory`, `expect_device_properties`. Important runtime/library calls include `acc_get_property_string`, `strcmp`, `fprintf`, `abort`, `acc_get_property`.

## Control Flow
The file is organized around helper symbols `expect_device_string_properties`, `expect_device_memory`, `expect_device_properties` rather than a standalone `main`. Those helpers are meant to be compiled or referenced by another testcase, which supplies the outer control flow.

## Dependencies
Direct source dependencies are `<openacc.h>`, `<stdlib.h>`, `<stdio.h>`, `<string.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled.

## Test/Build Signals
DejaGNU treats this as a compile-only test, so the primary signal is successful compilation under the annotated options and targets.
