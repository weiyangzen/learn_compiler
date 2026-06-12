# Research: sources/llvm-project/bolt/test/X86/Inputs/static_exe.s

## Purpose
This tiny assembly fixture models a static executable entry function with an explicit trap instruction. It helps test BOLT behavior on binaries that do not depend on dynamic calls.

## Important APIs/Data Structures
The only function is `main`. Its body sets up `%rbp`, executes `hlt`, then contains code to return zero. The `hlt` instruction is the key machine-level feature.

## Control Flow
`main` pushes and sets the frame pointer, executes `hlt`, then would move zero to `%eax`, restore `%rbp`, and return if execution continued past the halt. The halt makes the normal return path architecturally unusual.

## Dependencies
The file depends only on x86-64 instruction semantics and assembler support for function symbols. It has no external symbols, PLT entries, or dynamic linker dependencies.

## Integration Points
BOLT integrates this input through basic function discovery and handling of trap or privileged instructions inside otherwise normal functions. It is relevant to static-executable tests where external dynamic metadata is absent.

## Risks
Optimizations that assume all instructions are ordinary user-mode control flow can mishandle `hlt`. Reordering or deleting the apparent post-`hlt` return path may change diagnostics or expected disassembly.

## Test/Build Signals
Signals include successful assembly and BOLT processing without requiring dynamic sections. Disassembly should still show `hlt` inside `main` after rewriting unless the test explicitly expects trap handling changes.
