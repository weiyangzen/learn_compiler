# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-2.h

## Purpose
Macro template header used to instantiate OpenACC loop tests under different clause combinations. The includer supplies macro parameters that change directive spelling, loop partitioning, and generated helper names, so the header acts as a test generator instead of a standalone translation unit.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine`, `#pragma acc PK loop L F`, `#pragma acc loop S`.
- Defined entry points/helpers: `noreturn`, `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, ... .
- Important state/macros: `#define VARS`; `int a[1500];`; `float b[10][15][10];`; `#define SC`; ... .

## Control Flow
The file is organized around helper entry points `noreturn`, `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, .... Across those bodies it uses 3 OpenACC pragma site(s), 63 loop construct(s), and 0 explicit assertion/abort check(s), so control flow is mostly a sequence of setup, offload, and postcondition validation steps.

## Dependencies
- Referenced by other listed files: `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.h`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.h`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.h`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.h`.

## Integration Points
- OpenACC directive integration: `routine`, `PK`, `loop`.
- Source-level integration: companion listed files include or reference this unit to build a variant matrix instead of duplicating logic.

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.
- As a macro template, correctness depends on includer-provided macros; accidental macro drift changes the generated test surface without touching this file directly.

## Test/Build Signals
- No DejaGNU directives live in this file itself; build/run expectations are inherited from the including or companion test source.
- Static signal summary: 17 function definition(s), 3 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
