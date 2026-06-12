# Research: sources/libunwind/src/hppa/Gresume.c

## Purpose
Implements HPPA cursor resumption, including Linux signal-frame resumption and generic machine-state restoration through address-space callbacks.

## Important APIs/Data Structures
Key routines are `hppa_local_resume()`, `establish_machine_state()`, and the public `unw_resume()`. The code uses `struct cursor`, `ucontext_t`, and target signal-frame metadata.

## Control Flow
`unw_resume()` rejects a zero IP, copies all register state from the cursor into the underlying address space via `establish_machine_state()`, and then invokes the address-space resume callback. For local Linux unwinding, `hppa_local_resume()` first refreshes proc-info, then either invokes a custom `rt_sigreturn` trampoline if the cursor represents a signal frame or calls `setcontext()` with the updated `ucontext_t`.

## Dependencies
Depends on `unwind_i.h`, Linux syscall numbers for `rt_sigreturn`, `setcontext`, and target register access helpers.

## Integration Points
This is the execution-resume endpoint of the HPPA backend. It relies on register access from `Gregs.c`, cursor state from `Gstep.c`, and local address-space callbacks from `Ginit.c`.

## Risks
Resume is inherently high risk because it mutates live machine state. Signal-frame handling is Linux-specific, and an inaccurate cursor state can crash the process or return into invalid code.

## Test/Build Signals
Meaningful validation requires integration tests that unwind and resume across ordinary frames and signal frames on HPPA Linux. Local-only unit testing is insufficient.
