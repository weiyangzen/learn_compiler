# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/terminating-continue.cpp

## Purpose
This fixture tests `bugprone-terminating-continue`, which replaces `continue` with `break` inside `do` loops whose condition is always false.

## Important APIs/Data Structures
The file defines functions `f` and `g` with `do while(false)`, `do while(0)`, `do while(nullptr)`, `do while(__null)`, nested loops, switches, range-for loops, and local variables.

## Control Flow
Warnings are expected for `continue` statements that target a terminating `do` loop. No-warning cases cover continues targeting inner loops or switches where control-flow semantics differ.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-terminating-continue %t`.

## Integration Points
It validates loop-target resolution, constant false condition evaluation, nested loop/switch handling, and fix-it replacement from `continue` to `break`.

## Risks
Replacing the wrong `continue` in nested loops would change behavior. Constant-expression recognition must be strict enough to avoid unsafe rewrites.

## Test/Build Signals
Passing means expected warnings and `CHECK-FIXES` replacements appear only for continues that terminate the outer false-condition do-loop.
