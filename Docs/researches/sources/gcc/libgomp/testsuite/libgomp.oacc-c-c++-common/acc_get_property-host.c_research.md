# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc_get_property-host.c

## Purpose
This OpenACC testcase exercises OpenACC device property query APIs. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `main`. Important runtime/library calls include `printf`.

## Control Flow
`main` contains the full test scenario. The program performs a straight-line setup/validation sequence and depends on explicit comparisons instead of framework callbacks.

## Dependencies
Direct source dependencies are `<openacc.h>`, `<stdio.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled.

## Test/Build Signals
DejaGNU treats this as a runtime test; success means the process exits cleanly without hitting `abort`, `assert`, or `error stop`.
