# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_init_standalone_preinit.cpp

## Purpose

`ubsan_init_standalone_preinit.cpp` installs standalone UBSan initialization in the ELF preinit array where supported.

## Important APIs and Data Structures

It defines `PreInitAsStandalone()` and places a function pointer in `.preinit_array` when `SANITIZER_CAN_USE_PREINIT_ARRAY` is enabled.

## Control Flow

The dynamic loader invokes the preinit function before regular constructors. That function calls `InitAsStandalone()`, giving UBSan early access to flags, interceptors, and signal handling.

## Dependencies

It depends on `ubsan_init.h` and sanitizer platform macros controlling preinit-array availability.

## Integration Points

This is the earliest standalone startup path for platforms that support preinit arrays and works with the constructor fallback in the adjacent standalone init file.

## Risks

Preinit code runs before much libc state is safe, which is why flag initialization has special environment handling. Section attributes must be correct for the target object format.

## Test and Build Signals

Build signals include object files containing a `.preinit_array` entry on supported platforms. Runtime signals are UBSan being initialized before global constructors and no preinit usage on unsupported platforms.
