# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bounds_deduction_non_const.c

## Purpose
This file tests bounds deduction from non-constant comparisons. It covers 64-bit and 32-bit jump operations with equality, inequality, unsigned ordering, and signed ordering.

## Important APIs and Data Structures
There are thirty naked socket programs named `deducing_bounds_from_non_const_1` through `_30`, each annotated `__success` with return values. Descriptions encode the comparison family, such as `jmp64 <non_const> == <const>` or `jmp32 <const> s<= <non_const>`.

## Control Flow
Each program builds a non-constant scalar, compares it against a constant or another scalar in a specific branch form, and returns a value proving the verifier deduced the intended range.

## Dependencies
The file depends on the verifier's scalar range engine, socket program type, inline BPF assembly, and `bpf_misc.h` annotations.

## Integration Points
The verifier selftest runner uses the descriptions and return annotations to validate all comparison forms.

## Risks
The test is sensitive to subtle signed versus unsigned range semantics. A verifier change may preserve safety but alter which return path is statically proven.

## Test/Build Signals
All programs are expected to verify successfully and produce their annotated return values.
