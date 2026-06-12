# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-2.h

## Purpose
This header provides reusable definitions for canonical OpenMP for-loop lowering across schedules, loop types, and collapse cases. It is not a standalone dg test; instead it centralizes macros, helper routines, or loop templates that listed companion files include to instantiate multiple related cases. In this subset, the header exposes noreturn, VARS, SC, OMPTGT, OMPTEAMS, OMPTO, OMPFROM so the surrounding tests can vary directives without duplicating the core kernel.

## Important APIs/Data Structures
Defined entry points include `noreturn`. Preprocessor hooks that shape the generated test include `VARS`, `SC`, `OMPTGT`, `OMPTEAMS`, `OMPTO`, and `OMPFROM`.

## Control Flow
When this header is included, it emits helper code rather than executing immediately. The generated control flow revolves around noreturn and macro-controlled OpenMP directives such as none. That structure lets companion translation units reuse the same loop body or verification logic while swapping schedules, transforms, or offload wrappers.

## Dependencies
Within the listed subset it is consumed by `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-1.h`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-14.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-15.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-2.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-3.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-4.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-5.c`, and `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-6.c`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are reuse by listed companions `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-1.h`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-14.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-15.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-2.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-3.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-4.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-5.c`, and `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/for-6.c`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Loop-schedule tests are exposed to canonicalization bugs in bounds, step direction, collapse math, or pointer-iterator handling.

## Test/Build Signals
The primary signal is return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
