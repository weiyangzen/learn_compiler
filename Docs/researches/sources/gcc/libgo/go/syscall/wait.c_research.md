# Research: sources/gcc/libgo/go/syscall/wait.c

## Purpose
This file exposes OS-independent helpers for interrogating `wait` status words from Go. By keeping the bit interpretation in C and using libc/OS macros, libgo avoids reimplementing platform-specific wait-status layout logic in Go.

## Important APIs/Data Structures
- Exported methods on Go’s `syscall.WaitStatus` namespace:
  - `Exited`
  - `Signaled`
  - `Stopped`
  - `Continued`
  - `CoreDump`
  - `ExitStatus`
  - `Signal`
  - `StopSignal`
  - `TrapCause`
- Takes `uint32_t *w` for the raw wait status word
- Uses POSIX macros `WIFEXITED`, `WIFSIGNALED`, `WIFSTOPPED`, `WIFCONTINUED`, `WCOREDUMP`, `WEXITSTATUS`, `WTERMSIG`, `WSTOPSIG`

## Control Flow
Each helper is a thin wrapper around standard wait macros:
1. Predicate helpers return whether a given status property holds.
2. Value helpers first check the matching predicate and return `-1` when the value is not applicable.
3. `TrapCause` is Linux-specific: it only reports a cause when the process is stopped by `SIGTRAP`, otherwise `-1`.

Compatibility macros are provided when `WCOREDUMP` or `WIFCONTINUED` are absent.

## Dependencies
- `<stdint.h>`
- `<sys/wait.h>`
- `runtime.h`
- Linux `SIGTRAP` semantics for the Linux-only part of `TrapCause`

## Integration Points
- This file is the C side of Go `syscall.WaitStatus` query methods.
- Keeping the logic in C centralizes platform-specific wait encoding behind a stable Go API.
- The fallback definitions let the same Go-level API compile on systems lacking some wait macros.

## Risks
- The helpers assume the raw wait status fits the expected `uint32_t` layout for the target libc.
- `TrapCause` is intentionally Linux-only, so callers must handle `-1` elsewhere.
- Any mismatch between Go’s stored wait word and the host `wait.h` interpretation would produce incorrect results, though using C macros minimizes that risk.

## Test/Build Signals
- The header comment explicitly says C is used to make extraction OS-independent.
- Predicate/value pair coverage suggests these functions are exercised indirectly through process-control tests in the Go syscall package.
