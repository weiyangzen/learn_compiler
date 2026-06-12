# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/internalcall.S

## Purpose
This assembly fixture contains reduced X86 internal-call patterns inspired by core-dump and MKL-style code, where call/pop sequences compute addresses inside functions.

## Important APIs and Data Structures
The important functions are `getCallback`, `getCallback2`, `getCallback3`, and internal label `getCallback_inlined`. They use local labels such as `.Lnext_instr`, `.Lbb`, and callback blocks returning `0xDEADBEEF`.

## Control Flow
Each helper manipulates the stack, performs a call to a nearby local label, pops the return address, adjusts it to a callback block, and returns it to the C harness. `getCallback2` loops through an internal call sequence; `getCallback3` has a pseudo-inlined helper.

## Dependencies
It depends on x86_64 assembly, CFI directives, and the parent C harness.

## Integration Points
It integrates with BOLT analysis of internal calls that should not be mistaken for ordinary function calls or broken during rewriting.

## Risks
These patterns are fragile because BOLT must recover control flow around calls whose purpose is address materialization. CFI/prologue changes can alter unwinding or disassembly.

## Test/Build Signals
Signals are parent tests executing returned callbacks successfully and BOLT preserving the internal address computations.
