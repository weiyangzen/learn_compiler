# Research: sources/llvm-project/bolt/test/runtime/X86/shrinkwrapping-pushpop.s

## Purpose
This X86 regression test checks that BOLT identifies when a restore is a regular load rather than a `pop`, avoiding invalid push/pop shrink-wrapping assumptions.

## Important APIs/data structures
The assembly defines `main` with `%rbx` saved by `pushq` but restored by `mov -0x08(%rbp), %rbx`, followed by `leaveq`. `FDATA` marks the cold `%rbx` use.

## Control flow
`main` conditionally enters a cold block using `%rbx` and then returns through an epilogue that restores `%rbx` with a load.

## Dependencies
The test uses `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration points
It exercises BOLT frame optimization and classification of spill/restore pairs.

## Risks
Treating the load restore as a pop would corrupt stack layout or generate wrong epilogue code. The fixture suppresses the actual `puts` call so push-pop mode is not disabled by unknown stack alignment requirements.

## Test/build signals
`FileCheck` expects one load/store shrink-wrap move and zero push/pop moves; the bolted binary must execute.
