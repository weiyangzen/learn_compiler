# Research: sources/llvm-project/bolt/test/X86/Inputs/jump_table_icp.s

## Purpose
This assembly fixture exercises BOLT handling of jump-table indirect-call-promotion data. It models a program with a hot loop in `main` calling two switch-like helpers, `_Z3inci` and `_Z7inc_dupi`, each implemented through an indexed jump table with branch-count `FDATA` annotations.

## Important APIs/Data Structures
The callable symbols are `main`, `_Z3inci`, and `_Z7inc_dupi`. External APIs are `rand@PLT` plus normal x86-64 call/return machinery. Important data structures are the quoted jump-table symbols `"JUMP_TABLE/_Z3inci.0"` and `"JUMP_TABLE/_Z7inc_dupi.0"`, the global `total` in `.bss`, and `FDATA` call/branch records that describe hot calls and per-target jump-table counts.

## Control Flow
`main` loops until a large counter exceeds `0x98967f`, derives two values modulo seven from `rand`, calls `_Z3inci` and `_Z7inc_dupi`, combines their results into an accumulator, and returns whether the accumulator is zero. Each helper checks whether its argument is above five; in-range values dispatch through a six-entry jump table, update `total`, load a small return value, and merge at a shared return block. Out-of-range values take a direct fallback that returns the argument plus one.

## Dependencies
The file depends on x86-64 System V ABI conventions, assembler support for quoted symbol names, `.cfi_*` unwind directives, `.rodata` jump tables, and BOLT profile parsing of `FDATA` records. Runtime linkage needs `rand` but otherwise uses only local symbols.

## Integration Points
BOLT consumes this input through function boundary discovery, jump-table recognition, indirect-branch target accounting, and ICP transforms that may use profile weights to clone or specialize hot jump-table paths. The `main` call-site `FDATA` records integrate call graph profile data with the callee-local jump-table edge records.

## Risks
The main risks are misidentifying quoted jump-table symbols, losing target weights during layout, or treating the duplicated helper as equivalent to `_Z3inci` despite different side effects on `total`. Incorrect ICP can create direct branches to the wrong case block or break the merge return blocks.

## Test/Build Signals
Useful signals are successful assembly, BOLT parsing of all `FDATA` records, recognition of both jump tables, and rewritten output that preserves the case counts and still links against `rand`. Disassembly after rewriting should show valid targets for every jump-table entry.
