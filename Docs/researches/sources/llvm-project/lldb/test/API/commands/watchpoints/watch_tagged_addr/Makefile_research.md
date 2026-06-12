# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/watch_tagged_addr/Makefile

## Purpose
This makefile builds the tagged-address watchpoint C fixture with AArch64 pointer-authentication-capable code generation.

## Important APIs/Data Structures
Important build variables are `C_SOURCES := main.c` and `CFLAGS_EXTRAS := -march=armv8.3-a`; shared behavior is imported with `include Makefile.rules`.

## Control Flow
The LLDB harness compiles `main.c` with the extra architecture flag, then the Python test runs only on supported AArch64 Linux targets with pointer authentication.

## Dependencies
Depends on adjacent `main.c`, shared LLDB make rules, and a compiler/target accepting `-march=armv8.3-a`.

## Integration Points
Used by `TestWatchTaggedAddress.py`, which requires PAC instructions in the inferior source.

## Risks
- The architecture flag is target-specific and can fail on unsupported toolchains.
- Removing it may break assembly instructions such as `pacdza` and `autdza`.

## Test and Build Signals
- C build succeeds for AArch64 armv8.3-a-capable targets.
- Runtime validation is gated by the Python test's architecture and OS skips.
