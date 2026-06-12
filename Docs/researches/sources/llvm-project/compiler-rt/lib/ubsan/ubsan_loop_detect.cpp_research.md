# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_loop_detect.cpp

## Purpose

`ubsan_loop_detect.cpp` detects tight trap loops caused by repeated UBSan trap instructions on selected x86 Linux builds.

## Important APIs and Data Structures

It defines `__ubsan_is_trap_loop(void *c)`, `__ubsan_install_trap_loop_detection()`, and an internal `SigprofHandler()` when supported; otherwise it provides inert stubs.

## Control Flow

The installer registers a `SIGPROF` handler. The handler inspects the interrupted context and calls `_exit(1)` when `__ubsan_is_trap_loop()` recognizes a repeated trap-loop pattern, preventing a process from spinning indefinitely.

## Dependencies

Supported code depends on Linux signal APIs, `ucontext_t`, x86 instruction bytes/context registers, and sanitizer platform macros.

## Integration Points

Standalone UBSan initialization calls trap-loop detection setup so fatal trap-mode failures do not hang indefinitely in problematic loops.

## Risks

Instruction decoding is architecture-specific and intentionally narrow. Signal handlers must be async-signal-safe. False positives would terminate healthy programs, while false negatives leave trap loops running.

## Test and Build Signals

Build signals are platform-gated compilation of real versus stub implementation. Runtime signals include trap-mode sanitizer tests not hanging and unsupported platforms compiling with no-op functions.
