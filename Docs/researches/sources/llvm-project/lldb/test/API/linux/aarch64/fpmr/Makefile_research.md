# Research: sources/llvm-project/lldb/test/API/linux/aarch64/fpmr/Makefile

## Purpose

This Makefile connects the AArch64 FPMR LLDB API test to the standard LLDB test build system. It declares that `main.c` is the C source used to build the inferior executable.

## Important APIs/Data Structures

The key variables are `C_SOURCES := main.c` and the included `Makefile.rules`. `C_SOURCES` tells the LLDB harness which source to compile, while `Makefile.rules` supplies default compiler, linker, artifact, and cleanup behavior.

## Control Flow

The Makefile has no custom targets. Control is delegated to `Makefile.rules`, which reads `C_SOURCES`, builds `a.out`, and places it where `TestAArch64LinuxFPMR.py` can load it through `self.getBuildArtifact("a.out")`.

## Dependencies

It depends on LLDB's shared API test make infrastructure and on a compiler capable of assembling the system-register inline assembly in `main.c` for AArch64.

## Integration Points

The Python test calls `self.build()`, which uses this Makefile. The resulting executable is then loaded into LLDB for live register testing.

## Risks

Because there are no architecture-specific flags here, the build relies on the surrounding LLDB test configuration to target AArch64. If the harness does not select the right compiler/target, the inline assembly in `main.c` will fail to compile.

## Test and Build Signals

The primary signal is that `self.build()` produces `a.out` successfully. Any compile failure in `main.c` or missing shared `Makefile.rules` support prevents the live FPMR test from running.
