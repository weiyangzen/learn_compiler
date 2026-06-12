# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc_map_data-device_already-3.c

## Purpose
This OpenACC testcase exercises OpenACC map-table collision diagnostics. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `main`. Notable directives/constructs include `acc declare create (global_var)`. Important runtime/library calls include `acc_deviceptr`, `assert`, `fprintf`, `acc_map_data`.

## Control Flow
`main` contains the full test scenario. The usual pattern is: initialize host data, enter one or more OpenMP/OpenACC constructs, then validate observed values or runtime state and terminate via `abort()`/`assert()` on any mismatch.

## Dependencies
Direct source dependencies are `<assert.h>`, `<stdio.h>`, `<openacc.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled. Textual output and dump matching are fragile: small wording changes, capitalization changes, or target-specific formatting differences can break the test without a runtime bug. Negative tests also rely on the runtime choosing the expected failure path and diagnostic string, which is easy to perturb while refactoring error handling.

## Test/Build Signals
The practical success signal is still conventional testsuite behavior: compile the file in its harness configuration and observe that all explicit runtime checks pass. The test also matches specific stdout/stderr patterns, so diagnostic text or device-print output is an observable part of the expected result. Some paths are expected to fail deliberately; in those cases, the correct failure mode and message are the success condition. A good runtime validation signal is stable map-table bookkeeping: presence queries, map/unmap operations, or expected diagnostics should all agree with the intended object lifetime.
