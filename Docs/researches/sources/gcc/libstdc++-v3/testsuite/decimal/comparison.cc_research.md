# Research: sources/gcc/libstdc++-v3/testsuite/decimal/comparison.cc

## Purpose
- Checks the relational and equality operators for decimal types across decimal and integral operands, covering the full comparison lattice for all three decimal widths.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: compare_eq_32, compare_ne_32, compare_lt_32, compare_le_32, compare_gt_32, compare_ge_32, compare_eq_64, compare_ne_64, compare_lt_64, compare_le_64
- Harness macro: `VERIFY` from `<testsuite_hooks.h>` is used for observable result checks

## Control Flow
- `main` drives the scenario by calling compare_eq_32, compare_ne_32, compare_lt_32, compare_le_32, compare_gt_32, compare_ge_32, compare_eq_64, compare_ne_64, compare_lt_64, compare_le_64 in sequence.

## Dependencies
- Direct includes: <decimal/decimal>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-require-effective-target dfprt }
- Target dependency: the file only matters on platforms advertising decimal floating-point support through `dfp` or `dfprt`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- This file exercises the `<decimal/decimal>` extension surface and therefore acts as a conformance/regression gate for the libstdc++ decimal TR implementation.

## Risks
- Coverage is target-limited because decimal TR support is not universal; unsupported builders simply skip these tests.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-require-effective-target dfprt }
