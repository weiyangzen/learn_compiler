# Research: sources/libunwind/src/hppa/Ginit_remote.c

## Purpose
Initializes an HPPA unwind cursor for remote unwinding against a caller-provided address space and opaque argument.

## Important APIs/Data Structures
Exports `unw_init_remote(unw_cursor_t *cursor, unw_addr_space_t as, void *as_arg)`.

## Control Flow
In non-local-only builds the function ensures target init, stores the remote address space and its callback argument into the cursor’s DWARF state, and invokes `common_init()` with `use_prev_instr` disabled.

## Dependencies
Depends on `init.h`, `unwind_i.h`, and `tdep_init()`.

## Integration Points
Used by ptrace-like or custom remote unwinders built on the HPPA backend.

## Risks
Remote unwinding correctness depends entirely on the supplied address-space callbacks. The function itself does not validate that the accessor set is complete.

## Test/Build Signals
Runtime coverage should include remote memory/register backends and failure behavior in local-only builds.
