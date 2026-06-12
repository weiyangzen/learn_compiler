# Research: sources/llvm-project/compiler-rt/include/sanitizer/ubsan_interface.h

## Purpose

`ubsan_interface.h` exposes UBSan public hooks for default options, suppressions, and trap-loop detection support.

## Important APIs/Data Structures

The header declares `__ubsan_default_options()`, `__ubsan_default_suppressions()`, `__ubsan_install_trap_loop_detection()`, and `__ubsan_is_trap_loop(void *uc)`. It does not expose public structs.

## Control Flow

Applications may provide default option and suppression functions. A single-threaded program can install interval-timer-based trap-loop detection, or custom signal handlers can call `__ubsan_is_trap_loop()` with a `ucontext_t` pointer to identify loops produced by `-fsanitize-trap-loop`.

## Dependencies

The header depends on `sanitizer/common_interface_defs.h` for sanitizer ABI declarations and uses C linkage for runtime symbols.

## Integration Points

UBSan runtime initialization consumes the option and suppression hooks. Trap-loop detection integrates with signal handling and platform context inspection, currently documented as Linux/x86-specific.

## Risks

The trap-loop installation API is intended only for single-threaded programs because interval timers may be delivered to an arbitrary thread. Unsupported platforms must not assume these functions provide detection. User option/suppression strings must match UBSan's parsers.

## Test/Build Signals

Build signals are successful header inclusion and runtime symbol resolution. Runtime signals include default options and suppressions being observed, trap-loop detection installing on supported Linux/x86 builds, and `__ubsan_is_trap_loop()` returning true for generated trap-loop contexts.
