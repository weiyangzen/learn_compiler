# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc_get_property-gcn.c

## Purpose
This OpenACC testcase exercises OpenACC device property query APIs. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `test_setup`, `check_agent_properties`, `main`. Important runtime/library calls include `hsa_status_t`, `dlsym`, `fprintf`, `abort`, `dlopen`, `hsa_init_fn`, `hsa_agent_get_info_fn`, `hsa_system_get_info_fn`, `hsa_iterate_agents_fn`. Key data structures or declarations visible in the file are `name`, `vendor_name`, `driver`.

## Control Flow
Helper routines `test_setup`, `check_agent_properties` factor out reusable checks or kernels before `main` orchestrates the scenario. The program performs a straight-line setup/validation sequence and depends on explicit comparisons instead of framework callbacks.

## Dependencies
Direct source dependencies are `<dlfcn.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<openacc.h>`, `<hsa.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform. Vendor runtime libraries are part of the dependency surface, so changes in those APIs can affect this test even when libgomp itself is unchanged.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled.

## Test/Build Signals
DejaGNU treats this as a runtime test; success means the process exits cleanly without hitting `abort`, `assert`, or `error stop`. Special build options used by the harness include `-ldl`.
