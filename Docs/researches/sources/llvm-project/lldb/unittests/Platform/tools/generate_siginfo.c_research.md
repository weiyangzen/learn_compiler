# Research: sources/llvm-project/lldb/unittests/Platform/tools/generate_siginfo.c

## Purpose
This standalone C tool prints offsets and sizes for `siginfo_t` fields on supported host platforms. It appears intended to help maintain expected layouts in `PlatformSiginfoTest.cpp`.

## Important APIs and Data Structures
The central data structure is native `siginfo_t`. The tool uses macros around `offsetof` and `sizeof` to print field metadata. Conditional sections target glibc/Linux, FreeBSD, and NetBSD layouts.

## Control Flow
At compile time, platform macros select which `siginfo_t` field paths are emitted. At runtime, `main` prints lines containing field names, byte offsets, and byte sizes for the active platform.

## Dependencies
Dependencies are C standard headers and OS signal headers that define `siginfo_t` and its nested implementation fields.

## Integration Points
The output informs LLDB platform siginfo tests by documenting native ABI layout data for comparison with platform-generated compiler types.

## Risks
Native `siginfo_t` internals are implementation-specific and often hidden behind libc/OS feature macros. The tool may need platform-specific compile flags or updates when libc field names change.

## Test/Build Signals
This file is a helper rather than a declared test target in the listed CMake files. A useful signal is successful compilation on Linux/FreeBSD/NetBSD and output that matches `PlatformSiginfoTest.cpp` expectations.
