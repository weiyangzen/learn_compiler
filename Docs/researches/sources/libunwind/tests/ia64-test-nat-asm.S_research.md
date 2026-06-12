# Research: sources/libunwind/tests/ia64-test-nat-asm.S

## Purpose
Implements the IA64 assembly save/check scenarios used to stress NaT-bit handling across many register classes and storage locations.

## Important APIs/Data Structures
Defines helpers such as `flushrs`, `save_static_to_stacked`, `save_static_to_fr`, `save_static_to_br`, `save_static_to_mem*`, `save_static_to_scratch`, `save_pr`, and `rotate_regs`.

## Control Flow
Each helper deliberately moves incoming values and NaT states through one storage mechanism, calls the next function in the chain, and then restores architectural state so the C-side checker can inspect what libunwind reconstructed from the frame.

## Dependencies
Called extensively by [Gia64-test-nat.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/Gia64-test-nat.c).

## Integration Points
Built into `Gia64-test-nat` and `Lia64-test-nat` through the `_SOURCES` entries in `tests/Makefile.am`.

## Risks
This file encodes many delicate IA64 conventions including NaT propagation, predicate save/restore, and register-stack behavior; a small assembly bug can masquerade as a libunwind regression.

## Test/Build Signals
Directly part of the IA64 NaT test target wiring in `Makefile.am`.
