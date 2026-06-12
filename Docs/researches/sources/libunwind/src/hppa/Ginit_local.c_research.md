# Research: sources/libunwind/src/hppa/Ginit_local.c

## Purpose
Initializes an HPPA unwind cursor from a local `ucontext_t`, with support for both ordinary call frames and signal-frame semantics.

## Important APIs/Data Structures
Exports `unw_init_local()` and `unw_init_local2()`. The shared helper is `unw_init_local_common()`.

## Control Flow
On non-remote-only builds, the common helper ensures target initialization, sets the cursor’s address space to `unw_local_addr_space`, stores the `ucontext_t` as `as_arg`, and calls `common_init()` with the desired `use_prev_instr` policy. `unw_init_local()` defaults to normal-call semantics, while `unw_init_local2()` accepts `UNW_INIT_SIGNAL_FRAME` to disable the previous-instruction adjustment.

## Dependencies
Depends on `unwind_i.h`, `init.h`, and `tdep_init()`.

## Integration Points
This is the primary entry point for starting local HPPA unwinding from a captured context.

## Risks
Correct `use_prev_instr` selection is important for boundary-sensitive FDE lookups. Misclassification of signal frames would produce off-by-one IP errors.

## Test/Build Signals
Tests should cover ordinary stack walking, signal-frame initialization via `unw_init_local2()`, and local-only build behavior.
