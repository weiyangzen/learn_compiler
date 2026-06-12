# Research: sources/gcc/libitm/config/linux/alpha/futex_bits.h

## Purpose
Implements the Alpha-specific raw futex syscall wrapper used by libitm’s Linux locking code. It exists because the generic libc-based path is not used uniformly across all architectures.

## Important APIs/Data Structures
Defines `SYS_futex` when missing and provides `static inline long sys_futex0(std::atomic<int> *addr, int op, int val)`. The wrapper uses explicit Alpha register bindings such as `$0`, `$16`-`$19` and interprets the syscall error indicator returned in `$19`.

## Control Flow
The function loads syscall arguments into the expected registers, executes `callsys`, and then converts the Alpha syscall convention into the libitm convention of returning either a nonnegative result or a negative errno. Error normalization happens after the inline assembly based on the error flag register.

## Dependencies
Depends on Alpha Linux syscall numbering, inline assembly, and `std::atomic<int>` from the including futex headers. `config/linux/futex.cc` is the direct consumer.

## Integration Points
This file plugs Alpha into the common Linux futex wrapper layer used by `config/linux/rwlock.cc`. It is not user-facing; its only callers are libitm internal wait/wake helpers.

## Risks
Syscall wrappers are brittle because calling convention mistakes only show up under contention when futexes are actually exercised. Error-sign handling is architecture-specific, so a subtle bug could convert errors into false success or vice versa.

## Test/Build Signals
Compilation of the inline assembly is the first build signal. Runtime contention tests that force `futex_wait` and `futex_wake` are the main correctness checks on Alpha.
