# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/reduction.h

## Purpose
Shared helper header for the reduction test family. It packages `_Pragma`-driven macros that instantiate OpenACC `parallel`/`loop reduction` checks for multiple data types and loop partitionings rather than providing a standalone executable.

## Important APIs/Data Structures
- OpenACC directive sites: `DO_PRAGMA (acc parallel gwv_par copy (res)) \`, `DO_PRAGMA (acc loop gwv_loop reduction (op:res)) \`, `DO_PRAGMA (acc parallel gwv_par copy(res)) \`.
- Important state/macros: `#define REDUCTION_H`; `#define DO_PRAGMA(x) _Pragma (#x)`; `#define check_reduction_op(type, op, init, b, gwv_par, gwv_loop) \`; `#define check_reduction_macro(type, op, init, b, gwv_par, gwv_loop) \`; ... .

## Control Flow
This header does not own a top-level program entry point. Instead it contributes macro-expanded helper bodies and loop nests that the including source turns into concrete tests; the header text itself contains 3 OpenACC pragma site(s) and 4 loop construct(s).

## Dependencies
- Referenced by other listed files: `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/reduction-1.c`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/reduction-2.c`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/reduction-3.c`, `sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/reduction-4.c`.

## Integration Points
- OpenACC directive integration: `parallel`, `loop`.
- Source-level integration: companion listed files include or reference this unit to build a variant matrix instead of duplicating logic.

## Risks
- As a macro template, correctness depends on includer-provided macros; accidental macro drift changes the generated test surface without touching this file directly.

## Test/Build Signals
- No DejaGNU directives live in this file itself; build/run expectations are inherited from the including or companion test source.
- Static signal summary: 0 function definition(s), 3 OpenACC pragma site(s), 2 explicit assertion/abort check(s).
