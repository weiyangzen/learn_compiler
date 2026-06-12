# Research: sources/llvm-project/bolt/test/runtime/Inputs/user_func_order.txt

## Purpose
This text fixture supplies a user-requested function order for BOLT runtime/function-reordering tests.

## Important APIs and Data Structures
The file contains two ordered entries: `main` followed by `fib`. There are no APIs or executable structures.

## Control Flow
Parent tests pass the file to BOLT options that consume function-order lists, causing layout to follow the listed sequence.

## Dependencies
It depends on parent tests defining functions with matching names.

## Integration Points
It integrates user-directed layout input with runtime tests that compile a matching program.

## Risks
Renaming either symbol or changing order can change expected function layout.

## Test/Build Signals
Signals come from parent tests checking BOLT accepts the file and emits the requested ordering.
