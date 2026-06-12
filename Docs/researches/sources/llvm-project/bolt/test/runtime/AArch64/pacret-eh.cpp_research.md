# Research: sources/llvm-project/bolt/test/runtime/AArch64/pacret-eh.cpp

## Purpose
This runtime test verifies that BOLT preserves exception unwinding for AArch64 binaries compiled with PAC return-address signing.

## Important APIs and Data Structures
The relevant functions are `bar()`, `foo()`, and `main()`. `bar` throws, `foo` catches and prints, and PACRET unwind metadata must remain valid after rewriting.

## Control Flow
The test builds with `-mbranch-protection=pac-ret`, runs BOLT, executes the BOLTed binary, and checks printed exception text.

## Dependencies
It depends on AArch64 PACRET, C++ exceptions, clang++, BOLT rewrite support, and FileCheck.

## Integration Points
It integrates BOLT's pointer-auth CFI handling with normal C++ exception runtime behavior.

## Risks
If return-address signing CFI is lost or corrupted, unwinding through signed frames can fail or abort.

## Test/Build Signals
Signals are successful rewrite and output `Exception caught: Exception from bar().`
