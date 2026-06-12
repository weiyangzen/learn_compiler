# Research: sources/gcc/libgomp/testsuite/libgomp.c/debug-1.c

## Purpose
Regression test for debug info around OpenMP scoping constructs; it executes many clauses under `-g -O0` so malformed debug lowering would show up as runtime breakage or compile-time failures.

## Important APIs/Data Structures
Principal OpenMP constructs are parallel private (v1k) firstprivate (v1j) shared (v1i) reduction (+:v1l); single private (v2i) firstprivate (v2k); parallel; master; single private (v3i) firstprivate (v3k); atomic; ... .

## Control Flow
The file is driven by f1, f2, f3, f4, f5, f6, f7, main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Harness directives request: do run; options "-g -O0".

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: do run; options "-g -O0".
