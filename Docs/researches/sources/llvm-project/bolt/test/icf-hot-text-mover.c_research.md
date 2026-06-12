# Research: sources/llvm-project/bolt/test/icf-hot-text-mover.c

## Purpose
This test ensures BOLT identical code folding does not fold functions placed in hot text mover sections such as `.never_hugify`.

## Important APIs and Data Structures
The relevant functions are identical noinline functions `FuncA` in `.text` and `FuncB` in `.never_hugify`, plus `main`. The important option is `--hot-text-move-sections=.never_hugify`.

## Control Flow
The test compiles the source, runs `llvm-bolt --icf` with ICF debug output enabled, and checks that no fold of `FuncA` and `FuncB` occurs despite identical bodies.

## Dependencies
It depends on an asserts build for `-debug-only=bolt-icf`, clang section attributes, BOLT ICF, and FileCheck.

## Integration Points
It integrates hot-text movement policy with the ICF optimization pass.

## Risks
If BOLT changes debug output or the policy for hot-text-mover section identity, the FileCheck expectations need adjustment. Optimizing compilation could also make functions non-identical, so the test uses `-O0`.

## Test/Build Signals
Signals are `ICF iteration 1` appearing and absence of `folding FuncB into FuncA` or the reverse.
