# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc-on-device.c

## Purpose
This OpenACC testcase exercises `acc_on_device` builtin/runtime behavior. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `Foo`. Important runtime/library calls include `acc_on_device`.

## Control Flow
The file is organized around helper symbols `Foo` rather than a standalone `main`. Those helpers are meant to be compiled or referenced by another testcase, which supplies the outer control flow.

## Dependencies
Direct source dependencies are `<openacc.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled. Textual output and dump matching are fragile: small wording changes, capitalization changes, or target-specific formatting differences can break the test without a runtime bug.

## Test/Build Signals
DejaGNU treats this as a compile-only test, so the primary signal is successful compilation under the annotated options and targets. `dg-final` checks inspect compiler or offload dumps after the build, which means pass/fail depends on internal dump content in addition to the final executable.
