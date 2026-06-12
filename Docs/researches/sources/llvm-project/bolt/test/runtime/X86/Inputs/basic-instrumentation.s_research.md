# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/basic-instrumentation.s

## Purpose
This X86 assembly fixture is a minimal `main` function used by runtime instrumentation tests.

## Important APIs and Data Structures
It defines a single global function `main` with a standard frame setup, zero return value, and `retq`.

## Control Flow
Parent tests assemble/link this file and then apply BOLT instrumentation or profile reuse.

## Dependencies
It depends on x86_64 assembly syntax and parent compile commands.

## Integration Points
It integrates as a small stable input under `runtime/X86/Inputs`.

## Risks
Changing the prologue or symbol name can affect parent disassembly or profile checks.

## Test/Build Signals
Signals are supplied by parent tests that consume the fixture; the file has no standalone RUN lines.
