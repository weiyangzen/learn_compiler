# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/structured-detach-underflow.c

## Purpose
Standalone OpenACC runtime/compiler test. It exercises structure layout, mapping, and copy/copyout behavior across OpenACC regions. The expected outcome is a controlled runtime failure/diagnostic, making negative-path behavior part of the contract.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc enter data copyin(mystr, localarr[0:16])`, `#pragma acc data attach(mystr.arr)`, `#pragma acc exit data detach(mystr.arr)`, `#pragma acc exit data copyout(mystr, localarr[0:16])`.
- Defined entry points/helpers: `main`.
- Important state/macros: `struct {`; `int *arr;`; `int localarr[16];`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 4 OpenACC pragma site(s), 0 loop construct(s), and 0 explicit assertion/abort check(s).

## Dependencies
- System headers: `<stdio.h>`.

## Integration Points
- OpenACC directive integration: `enter`, `data`, `exit`.
- Harness integration: `{ dg-skip-if "" { *-*-* } { "*" } { "-DACC_MEM_SHARED=0" } }`; `{ dg-output ".*CheCKpOInT1(\n|\r\n|\r)" }`; `{ dg-shouldfail "" }`; `{ dg-output "(\n|\r\n|\r)libgomp: attach count underflow(\n|\r\n|\r)$" }`.

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Negative-path tests depend on precise failure timing and diagnostic text, so benign runtime wording changes can invalidate the signal.

## Test/Build Signals
- `{ dg-skip-if "" { *-*-* } { "*" } { "-DACC_MEM_SHARED=0" } }`
- `{ dg-output ".*CheCKpOInT1(\n|\r\n|\r)" }`
- `{ dg-shouldfail "" }`
- `{ dg-output "(\n|\r\n|\r)libgomp: attach count underflow(\n|\r\n|\r)$" }`
- Static signal summary: 1 function definition(s), 4 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
