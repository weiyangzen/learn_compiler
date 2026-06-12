# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/present-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It exercises present-clause and mapped-memory semantics, including expected runtime failures when host pointers are not actually present on the device. The expected outcome is a controlled runtime failure/diagnostic, making negative-path behavior part of the contract.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc data present (a[0:N]) present (c[0:N]) present (b[0:N])`, `#pragma acc parallel`.
- Runtime/API symbols: `acc_deviceptr`, `acc_free`, `acc_malloc`, `acc_map_data`, `acc_unmap_data`.
- Defined entry points/helpers: `main`.
- Important state/macros: `int N = 8;`; `float *a, *b, *c, *d;`; `int i;`; `int ii;`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 2 OpenACC pragma site(s), 1 loop construct(s), and 0 explicit assertion/abort check(s).

## Dependencies
- System headers: `<openacc.h>`, `<string.h>`, `<stdio.h>`, `<stdlib.h>`, `<stdbool.h>`.

## Integration Points
- OpenACC directive integration: `data`, `parallel`.
- OpenACC runtime integration: `acc_deviceptr`, `acc_free`, `acc_malloc`, `acc_map_data`, `acc_unmap_data`.
- Harness integration: `{ dg-do run }`; `{ dg-skip-if "" { *-*-* } { "*" } { "-DACC_MEM_SHARED=0" } }`; `{ dg-output "CheCKpOInT(\n|\r\n|\r).*" }`; `{ dg-output "libgomp: present clause: not present on the device \\(addr: 0x\[0-9a-f\]+, size: \[0-9\]+ \\(0x\[0-9a-f\]+\\), dev: \[0-9\]+\\\)" }`; ... .

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Negative-path tests depend on precise failure timing and diagnostic text, so benign runtime wording changes can invalidate the signal.

## Test/Build Signals
- `{ dg-do run }`
- `{ dg-skip-if "" { *-*-* } { "*" } { "-DACC_MEM_SHARED=0" } }`
- `{ dg-output "CheCKpOInT(\n|\r\n|\r).*" }`
- `{ dg-output "libgomp: present clause: not present on the device \\(addr: 0x\[0-9a-f\]+, size: \[0-9\]+ \\(0x\[0-9a-f\]+\\), dev: \[0-9\]+\\\)" }`
- `{ dg-shouldfail "" }`
- Static signal summary: 1 function definition(s), 2 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
