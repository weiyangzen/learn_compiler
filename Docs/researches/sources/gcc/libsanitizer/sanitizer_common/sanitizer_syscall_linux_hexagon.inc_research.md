# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_linux_hexagon.inc

## Purpose
This include file implements raw Linux syscall entry for the Hexagon architecture.

## Important APIs/Data Structures
- `SYSCALL(name)` macro to `__NR_name`.
- `__asm_syscall(...)`: helper macro that performs `trap0(#1)` and returns `r0`.
- `__internal_syscall(...)` overloads for 0 through 6 arguments.
- `internal_syscall(...)` variadic macro dispatcher.
- `internal_iserror(...)` for Linux raw-return decoding.

## Control Flow
- Each overload loads the syscall number into `r6` and arguments into `r0` through `r5`, then executes `trap0(#1)`.
- The file also defines helpers for splitting long long values, though the visible overload set uses plain long arguments.
- `internal_iserror` converts raw negative return values into positive errno values for callers.

## Dependencies
- Hexagon register naming and inline assembly support.
- Linux syscall number macros and sanitizer integer typedefs.

## Integration Points
- Included by sanitizer runtime internals that need architecture-local syscall entry points.
- Conforms to the same external `internal_syscall` and `internal_iserror` contract as the other Linux ports.

## Risks
- Because Hexagon is a less common target, ABI regressions are easier to miss.
- The file contains architecture-specific helper macros and inline assembly that are harder to validate without target hardware or emulator coverage.

## Test/Build Signals
- The dedicated `trap0(#1)` sequence is the strongest architecture signal.
- The shared structural pattern with other syscall include files reduces conceptual risk, but uncommon-target testing remains important.
