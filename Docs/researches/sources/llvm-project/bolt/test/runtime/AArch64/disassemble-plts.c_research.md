# Research: sources/llvm-project/bolt/test/runtime/AArch64/disassemble-plts.c

## Purpose
This test checks BOLT's policy for disassembling AArch64 PLT stubs: non-BTI binaries should leave PLTs undisassembled, while BTI binaries should disassemble PLTs for safe handling.

## Important APIs and Data Structures
The C program imports `printf` and `exit` from libc. The important BOLT output is `Binary Function "__libc_start_main@PLT" after disassembly` for the BTI build.

## Control Flow
The test builds one ordinary AArch64 binary and one forced-BTI binary, runs `llvm-bolt --print-disasm` on each, and FileChecks the absence or presence of PLT disassembly.

## Dependencies
It depends on AArch64 lld linking, BTI flags, BOLT disassembly, and FileCheck.

## Integration Points
It integrates BTI detection with BOLT's binary-function discovery policy for PLT entries.

## Risks
If PLTs are disassembled in non-BTI mode, BOLT may expose unwanted rewrite surface. If PLTs are not disassembled in BTI mode, BTI patching may miss required landing pads.

## Test/Build Signals
Signals are no `@PLT` binary function dump in the non-BTI case and a decoded `adrp/ldr/add/br` PLT body in the BTI case.
