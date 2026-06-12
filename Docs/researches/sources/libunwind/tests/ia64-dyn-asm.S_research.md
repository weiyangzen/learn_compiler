# Research: sources/libunwind/tests/ia64-dyn-asm.S

## Purpose
Supplies IA64 assembly functions with hand-crafted prologues and epilogues so dynamic unwind-info registration can be validated precisely.

## Important APIs/Data Structures
Exports `func_add1`, `func_add3`, `func_vframe`, and matching `_end` labels.

## Control Flow
`func_add1` is a trivial leaf, `func_add3` saves and restores return state while indirect-calling through a function descriptor list, and `func_vframe` builds a variable-size frame with two distinct exit paths. The companion C test registers synthetic unwind regions that must describe these sequences accurately.

## Dependencies
Consumed by [ia64-test-dyn1.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/ia64-test-dyn1.c).

## Integration Points
Included in `ia64_test_dyn1_SOURCES` in `tests/Makefile.am`.

## Risks
The whole point is that these frames are unusual; incorrect region descriptions or calling-convention assumptions make the dynamic unwinder fail in non-obvious ways.

## Test/Build Signals
Directly part of the `ia64-test-dyn1` arch utility target.
