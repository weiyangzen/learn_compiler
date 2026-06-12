# Research: sources/llvm-project/bolt/test/runtime/X86/gotoff-large-code-model-2.s

## Purpose
This test covers BOLT handling of x86_64 large-code-model GOT-relative relocation sequences in a variant instruction order.

## Important APIs and Data Structures
Important symbols are `init_impls`, `main`, `.LC2`, `_GLOBAL_OFFSET_TABLE_`, and `puts`. Relocations include GOTPC64, GOTOFF64, and PLTOFF64 forms.

## Control Flow
`init_impls` computes the GOT base using a nearby label and `movabsq`, materializes the string address with `@gotoff`, computes `puts@pltoff`, and calls through it. BOLT rewrites only `init_impls` in lite mode and the output is executed.

## Dependencies
It depends on x86_64 assembler/linker support for large-code-model relocations, libc `puts`, and BOLT relocation handling.

## Integration Points
It integrates BOLT's relocation analysis with uncommon GOT/PLT address materialization sequences.

## Risks
If BOLT miscomputes the GOT base or offset relocation after moving code, the string or call target becomes invalid.

## Test/Build Signals
Signals are the BOLTed binary printing `Hello, world`.
