# Research: sources/llvm-project/lldb/tools/intel-features/intel-mpx/test/Makefile

## Purpose

`Makefile` builds the MPX command test inferior for the LLDB test suite.

## Important APIs and Data Structures

- Sets `LEVEL = ../../../../make`.
- Builds `main.cpp` through `CXX_SOURCES`.
- Adds MPX flags `-mmpx -fcheck-pointer-bounds -lmpxwrappers -lmpx -fuse-ld=bfd`.

## Control Flow

The LLDB test harness includes shared `Makefile.rules`, compiles the MPX-enabled C++ inferior, and links against MPX runtime libraries so bound-table entries exist for plugin testing.

## Dependencies

Depends on the LLDB test make infrastructure, GCC MPX compiler support, MPX libraries, and BFD linker availability.

## Integration Points

Used by `TestMPXTable.py` via `self.build()` before loading the plugin and debugging `a.out`.

## Risks

MPX compiler/runtime support has been removed or disabled on many modern systems, so the make flags can fail even on Linux x86. Linker choice is forced to BFD, which may not exist in all toolchains.

## Test and Build Signals

Build signals are successful `a.out` creation with MPX instrumentation. Runtime signals are executable startup and non-exit after `prctl(PR_MPX_ENABLE_MANAGEMENT)`.
