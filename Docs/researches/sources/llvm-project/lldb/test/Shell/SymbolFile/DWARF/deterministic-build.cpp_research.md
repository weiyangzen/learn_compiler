# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/deterministic-build.cpp

## Purpose

This Darwin-only LLDB shell test verifies that object files from deterministic builds are still found when the Mach-O `N_OSO` timestamp is zero. The program body is only `int main() { return 0; }`; the real purpose is validating debug object-file lookup under deterministic archive/link behavior.

## Important APIs/Data Structures

Important surfaces are lit substitutions `%clang_host`, `%lldb`, `FileCheck`, the `ZERO_AR_DATE=1` environment variable, and LLDB breakpoint commands. The relevant debug data is the Mach-O/stabs `N_OSO` object-file entry with a zero timestamp, not a C++ data structure.

## Control Flow

The test compiles this source to `%t.o` with `-g`, links with `ZERO_AR_DATE=1`, launches LLDB on the resulting binary, sets a breakpoint at this file's `main` line, runs, and exits. `FileCheck` looks for `stop reason = breakpoint`, proving LLDB loaded enough debug information to bind the source breakpoint despite deterministic timestamp metadata.

## Dependencies

It depends on Darwin system tooling, Clang invoking the ld64 linker, LLDB, and FileCheck. The `REQUIRES: system-darwin` line is significant because the timestamp behavior is Mach-O-specific.

## Integration Points

The test integrates with LLDB's object-file symbol loading and source breakpoint resolution for Darwin debug maps. It guards behavior needed by deterministic/reproducible build workflows where timestamps are intentionally normalized.

## Risks

The risk is that LLDB might treat a zero `N_OSO` timestamp as stale or invalid and skip the object file, causing source breakpoints and variable lookup to degrade. Toolchain changes around deterministic linking could also invalidate the setup if `ZERO_AR_DATE` stops producing the expected metadata.

## Test and Build Signals

A passing build compiles and links under Darwin, LLDB sets the source breakpoint at line 10, and the process stops at that breakpoint. Failure usually appears as an unresolved breakpoint or missing `stop reason = breakpoint`.
