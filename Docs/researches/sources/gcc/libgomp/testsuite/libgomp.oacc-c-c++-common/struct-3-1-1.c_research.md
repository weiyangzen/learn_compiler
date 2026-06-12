# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/struct-3-1-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It exercises structure layout, mapping, and copy/copyout behavior across OpenACC regions. The expected outcome is a controlled runtime failure/diagnostic, making negative-path behavior part of the contract.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc enter data create(s.a)`, `#pragma acc enter data create(s.b)`.
- Runtime/API symbols: `acc_is_present`.
- Defined entry points/helpers: `main`.
- Important state/macros: `struct s`; `char a;`; `float b;`; `struct s s;`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 2 OpenACC pragma site(s), 0 loop construct(s), and 3 explicit assertion/abort check(s).

## Dependencies
- System headers: `<assert.h>`, `<stdio.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `enter`.
- OpenACC runtime integration: `acc_is_present`.
- Harness integration: `{ dg-output ".*CheCKpOInT1(\n|\r\n|\r)" }`; `{ dg-output "(\n|\r\n|\r)libgomp: Trying to map into device \\\[\[0-9a-fA-FxX.\]+\\\) structure element when other mapped elements from the same structure weren't mapped together with it(\n|\r\n|\r)$" { target { ! openacc_host_selected } } } ! Scan for what we expect in the "XFAILed" case (without actually XFAILing).`; `{ dg-shouldfail "XFAILed" { ! openacc_host_selected } } ! ... instead of 'dg-xfail-run-if' so that 'dg-output' is evaluated at all.`; `{ dg-final { if { [dg-process-target { xfail { ! openacc_host_selected } }] == "F" } { xfail "[testname-for-summary] really is XFAILed" } } } ! ... so that we still get an XFAIL visible in the log.`; ... .

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.
- Negative-path tests depend on precise failure timing and diagnostic text, so benign runtime wording changes can invalidate the signal.
- Mapping/presence tests are tightly coupled to libgomp reference-count and descriptor bookkeeping, so small runtime ownership changes can alter pass/fail behavior.

## Test/Build Signals
- `{ dg-output ".*CheCKpOInT1(\n|\r\n|\r)" }`
- `{ dg-output "(\n|\r\n|\r)libgomp: Trying to map into device \\\[\[0-9a-fA-FxX.\]+\\\) structure element when other mapped elements from the same structure weren't mapped together with it(\n|\r\n|\r)$" { target { ! openacc_host_selected } } } ! Scan for what we expect in the "XFAILed" case (without actually XFAILing).`
- `{ dg-shouldfail "XFAILed" { ! openacc_host_selected } } ! ... instead of 'dg-xfail-run-if' so that 'dg-output' is evaluated at all.`
- `{ dg-final { if { [dg-process-target { xfail { ! openacc_host_selected } }] == "F" } { xfail "[testname-for-summary] really is XFAILed" } } } ! ... so that we still get an XFAIL visible in the log.`
- `{ dg-output "CheCKpOInT2(\n|\r\n|\r)" { target { openacc_host_selected } } }`
- Static signal summary: 1 function definition(s), 2 OpenACC pragma site(s), 3 explicit assertion/abort check(s).
