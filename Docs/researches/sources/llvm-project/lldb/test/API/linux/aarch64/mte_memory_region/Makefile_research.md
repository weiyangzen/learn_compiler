# Research: sources/llvm-project/lldb/test/API/linux/aarch64/mte_memory_region/Makefile

## Purpose

This Makefile connects the live AArch64 MTE memory-region test to the LLDB API test build system. It declares `main.c` as the inferior source.

## Important APIs/Data Structures

The only local setting is `C_SOURCES := main.c`, followed by `include Makefile.rules`. No explicit MTE compiler flags are set here.

## Control Flow

The LLDB test harness invokes the shared make rules through `self.build()`. Those rules compile `main.c` and emit the standard `a.out` artifact that the Python test loads.

## Dependencies

It depends on LLDB's shared test make infrastructure and on the test decorators/configuration to provide an AArch64 MTE-capable compiler environment. The source includes MTE constants and `mmap` flags that must be available through system headers or the build environment.

## Integration Points

`TestAArch64LinuxMTEMemoryRegion.py` calls `self.build()` and then loads the resulting executable. This Makefile is the build bridge between that Python test and the C inferior.

## Risks

Unlike the tag-access Makefile, this file does not add `-march=armv8.5-a+memtag`. That is acceptable because `main.c` does not use MTE instructions, but it still relies on Linux MTE constants and target support. Header availability or target misconfiguration can still break the build.

## Test and Build Signals

The primary signal is successful creation of `a.out`. A build failure prevents the live memory-region test from checking `memory tagging: enabled` on the mapped page.
