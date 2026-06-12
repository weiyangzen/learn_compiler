# Research: sources/llvm-project/lldb/test/API/linux/aarch64/gcs/Makefile

## Purpose

This Makefile declares the source for the AArch64 Guarded Control Stack LLDB API test and delegates the rest of the build to LLDB's shared test rules.

## Important APIs/Data Structures

The file defines `C_SOURCES := main.c` and includes `Makefile.rules`. There are no custom compiler flags or local targets.

## Control Flow

When the test harness runs `self.build()`, `Makefile.rules` compiles `main.c` into the standard test executable. The Python test then loads that executable as `a.out`.

## Dependencies

The Makefile depends on LLDB's API test make infrastructure and an AArch64-capable compiler/toolchain. The source file itself contains inline assembly and Linux `prctl` constants that require a compatible target environment.

## Integration Points

`TestAArch64LinuxGCS.py` relies on this Makefile for all live GCS tests. The generated executable is used for memory-region, fault, register, and expression-evaluation scenarios.

## Risks

No explicit feature flags are supplied here, so correctness relies on the test harness target configuration and compiler defaults. If the compiler or libc headers lag behind GCS support, `main.c` relies on local constant definitions but assembly support may still be a problem.

## Test and Build Signals

The main signal is that `self.build()` produces an executable that can run on a Linux AArch64 target with GCS support. Build failures block all live GCS tests in the directory.
