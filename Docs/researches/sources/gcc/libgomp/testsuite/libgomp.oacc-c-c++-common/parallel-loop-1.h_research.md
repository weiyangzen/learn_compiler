# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.h

## Purpose
Macro template header used to instantiate OpenACC loop tests under different clause combinations. The includer supplies macro parameters that change directive spelling, loop partitioning, and generated helper names, so the header acts as a test generator instead of a standalone translation unit.

## Important APIs/Data Structures
- Important state/macros: `#define S`; `#define N(x) M(x, G, none)`; `#define S auto`; `#define N(x) M(x, G, auto)`; ... .

## Control Flow
This header does not own a top-level program entry point. Instead it contributes macro-expanded helper bodies and loop nests that the including source turns into concrete tests; the header text itself contains 0 OpenACC pragma site(s) and 0 loop construct(s).

## Dependencies
- Local includes/implementation reuse: `parallel-loop-2.h`, `parallel-loop-2.h`, `parallel-loop-2.h`, `parallel-loop-2.h`.
- Referenced by other listed files: `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.c`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-loop-1.c`.

## Integration Points
- Source-level integration: companion listed files include or reference this unit to build a variant matrix instead of duplicating logic.

## Risks
- As a macro template, correctness depends on includer-provided macros; accidental macro drift changes the generated test surface without touching this file directly.

## Test/Build Signals
- No DejaGNU directives live in this file itself; build/run expectations are inherited from the including or companion test source.
- Static signal summary: 0 function definition(s), 0 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
