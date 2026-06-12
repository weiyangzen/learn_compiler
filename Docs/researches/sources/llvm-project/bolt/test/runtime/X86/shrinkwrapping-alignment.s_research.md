# Research: sources/llvm-project/bolt/test/runtime/X86/shrinkwrapping-alignment.s

## Purpose
This X86 test verifies shrink-wrapping honors propagated stack-alignment requirements across a cyclic call graph.

## Important APIs/data structures
The assembly defines `bar`, `main`, `foo`, and `mystring`. `bar` has a movable `%rbx` spill, `foo` uses `movdqa` requiring aligned stack access, and an unreachable path in `bar` calls `main` to form a cycle.

## Control flow
`main` calls `foo` and `bar`. `bar` conditionally uses `%rbx` in a cold block, then restores and returns; an unreachable branch calls `main` to force cycle analysis.

## Dependencies
The lit pipeline uses `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, and BOLT frame optimization with relocation support.

## Integration points
It targets `--frame-opt=all`, call-graph alignment propagation, and shrink-wrapping spill movement.

## Risks
If alignment requirements are not propagated through cycles, moving push/pop sequences can break stack alignment for SSE instructions or callees. The test intentionally avoids executing the cycle.

## Test/build signals
`FileCheck` expects BOLT to report one spill moved via load/store and zero via push/pop, and the output binary must execute.
