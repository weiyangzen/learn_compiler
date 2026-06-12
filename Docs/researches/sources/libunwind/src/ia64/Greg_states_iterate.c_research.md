# Research: sources/libunwind/src/ia64/Greg_states_iterate.c

## Purpose
- This file is the IA-64 placeholder for `unw_reg_states_iterate()`, the API that would iterate DWARF-style register-state transitions for a frame.
- Like `Gapply_reg_state.c`, it exists to satisfy the public API surface without providing a real IA-64 implementation yet.

## Important APIs/Data Structures
- The only exported entry point is `unw_reg_states_iterate(unw_cursor_t *cursor, unw_reg_states_callback cb, void *token)`.
- The function obtains a backend cursor pointer but otherwise does not inspect any cursor fields before returning an error.

## Control Flow
- The intended DWARF path is commented out and the implementation immediately returns `-UNW_EINVAL`.
- That makes the function a deliberate feature stub rather than a partial iterator with limited behavior.

## Dependencies
- The file depends on `unwind_i.h` for cursor definitions, callback types, and libunwind error codes.
- Its commented code shows the missing dependency is backend DWARF register-state iteration support.

## Integration Points
- The symbol keeps the IA-64 build link-compatible with consumers that expect the public API to exist.
- If reg-state iteration support is ever added, this file is where the backend would connect that capability to the generic cursor and callback contract.

## Risks
- The API can be called successfully at link time but will always fail at runtime, which is easy for consumers to miss if they do not exercise this path in tests.
- Because the stub is so small, it is also easy for maintainers to forget that IA-64 lacks the feature entirely.

## Test/Build Signals
- The expected signal is deterministic failure with `-UNW_EINVAL`, not functional iteration.
- There is no local verification logic; only higher-level API tests can confirm callers handle the unsupported feature path correctly.
