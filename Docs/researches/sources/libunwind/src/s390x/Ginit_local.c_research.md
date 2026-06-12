# Research: sources/libunwind/src/s390x/Ginit_local.c

## Purpose
Initializes a local S390X cursor from a live `ucontext`. It is the public entry point for local stack walking and lets callers choose signal-frame vs previous-instruction semantics for the starting PC.

## Important APIs/Data Structures
Important APIs are `unw_init_local()`, `unw_init_local2()`, and `unw_init_local_common()`. Important cursor fields are `dwarf.as`, `dwarf.as_arg`, `uc`, and `validate`.

## Control Flow
Rejects the operation in `UNW_REMOTE_ONLY` builds. Otherwise it ensures backend init has run, binds the cursor to `unw_local_addr_space`, stores the `ucontext` pointer, disables conservative validation for ordinary stepping, and calls `common_init()`. `unw_init_local2()` chooses `use_prev_instr` based on caller flags.

## Dependencies
Depends on `unwind_i.h`, `init.h`, and the local address-space singleton from `Ginit.c`.

## Integration Points
Bridges caller-provided local contexts into the initialized S390X cursor model used by step/resume/query operations.

## Risks
Main risks are the lifetime of the supplied `ucontext` and the policy choice to disable validation by default for ordinary local stepping.

## Test/Build Signals
Runtime signal is correct local backtraces from ordinary contexts and signal handlers using `UNW_INIT_SIGNAL_FRAME`.
