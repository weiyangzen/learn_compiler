# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_init_standalone.cpp

## Purpose

`ubsan_init_standalone.cpp` provides constructor-based startup for standalone UBSan when preinit arrays are not used.

## Important APIs and Data Structures

It defines `EarlySanitizerInit()` as an empty hook and a constructor-priority `UbsanStandaloneInitializer` whose constructor calls `InitAsStandalone()`.

## Control Flow

The translation unit creates a static initializer object. During process startup, its constructor runs before normal user code and initializes the UBSan runtime.

## Dependencies

It depends on `ubsan_init.h`, sanitizer common definitions for constructor attributes, and platform build configuration that selects standalone UBSan startup.

## Integration Points

This file complements `ubsan_init_standalone_preinit.cpp`; platforms/builds choose the appropriate early startup mechanism.

## Risks

Constructor priority and interaction with other sanitizer constructors affect whether flags and interceptors are ready before instrumented code executes. The empty `EarlySanitizerInit()` exists for common sanitizer integration expectations.

## Test and Build Signals

Build signals are standalone runtime objects including this file. Runtime signals include UBSan reports working before user constructors that trigger checks, without duplicate initialization.
