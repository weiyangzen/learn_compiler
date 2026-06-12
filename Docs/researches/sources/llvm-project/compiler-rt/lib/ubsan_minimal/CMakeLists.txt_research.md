# Research: sources/llvm-project/compiler-rt/lib/ubsan_minimal/CMakeLists.txt

## Purpose

`ubsan_minimal/CMakeLists.txt` builds the minimal UBSan runtime variant, which provides compact handler stubs rather than full diagnostics.

## Important APIs and Data Structures

It defines `UBSAN_MINIMAL_SOURCES`, `UBSAN_CFLAGS`, link flags/libs, the `ubsan-minimal` component, object library `RTUbsan_minimal`, and static/shared `clang_rt.ubsan_minimal` runtimes.

## Control Flow

CMake configures flags, disables RTTI, creates per-architecture object libraries, then emits static and, when supported, shared runtime targets with optional parent-target dependencies.

## Dependencies

It depends on compiler-rt CMake helpers, sanitizer common flags/link libraries, supported architecture lists, and `ubsan_minimal_handlers.cpp` plus `ubsan.syms.extra`.

## Integration Points

This file plugs the minimal runtime into compiler-rt's component and runtime build graph so Clang can link `-fsanitize-minimal-runtime` outputs.

## Risks

Architecture filtering and shared/static conditions must match compiler-rt platform support. Minimal runtime intentionally lacks full diagnostics, so linking the wrong runtime changes user-visible behavior.

## Test and Build Signals

Build signals include `RTUbsan_minimal` object libraries and `clang_rt.ubsan_minimal` archives/shared libraries for supported archs. Runtime signals are minimal handler messages and fatal behavior without full UBSan symbolization.
