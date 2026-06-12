# Research: sources/libunwind/src/ia64/Gregs.c

## Purpose
- This file implements IA-64 cursor register access, including scratch-register location resolution, NaT-bit management, stacked-register handling, and floating-point special cases.
- It is the core read/write path behind public register inspection APIs and internal stepping or resume helpers.

## Important APIs/Data Structures
- The main exported helpers are `ia64_scratch_loc()`, `tdep_access_reg()`, and `tdep_access_fpreg()`.
- Important internal helpers include `linux_scratch_loc()`, `hpux_scratch_loc()`, `update_nat()`, and `access_nat()`.
- The file relies heavily on cursor fields like `loc[]`, `cfm`, `eh_args`, `eh_valid_mask`, `sigcontext_addr`, and ABI-marker queries to interpret where a register value currently lives.

## Control Flow
- `ia64_scratch_loc()` dispatches to Linux- or HP-UX-specific scratch-register mapping logic and can synthesize locations inside signal contexts, interruption frames, or the normal current context.
- `tdep_access_reg()` switches over register classes, updating cursor caches for IP, CFM, PR, and exception arguments, resolving stacked registers through the RSE helpers, and routing NaT access through `access_nat()` when needed.
- `tdep_access_fpreg()` handles read-only `f0` and `f1`, fixed preserved FP registers, rotating FP registers via `rotate_fr()`, and scratch FP registers through `ia64_scratch_loc()`.

## Dependencies
- The file depends on `offsets.h`, `regs.h`, and `unwind_i.h`, plus backend helpers like `ia64_get()`, `ia64_put()`, `ia64_getfp()`, `ia64_putfp()`, `ia64_get_stacked()`, and `ia64_make_proc_info()`.
- It also depends on ABI-marker and signal-context conventions defined elsewhere in the IA-64 backend, especially for Linux interruption and sigtramp frames.

## Integration Points
- Public register-access APIs and internal resume logic both call through this layer, so it is the single point where cursor location metadata becomes actual register values.
- The save-location and step logic integrate indirectly by building or updating the `loc[]` model that this file interprets.

## Risks
- The file mixes normal frames, stacked-register semantics, NaT-bit propagation, signal frames, and exception-argument caching in one switch-heavy implementation, making it hard to modify safely.
- Incorrect NaT or scratch-location handling can produce values that look plausible but are architecturally wrong, which is especially dangerous during resume.

## Test/Build Signals
- Useful runtime signals are correct reads and writes of preserved state, correct read-only behavior for `r0`, `f0`, and `f1`, and stable access through signal-frame contexts.
- There are no file-local tests here; register correctness must be validated through end-to-end unwind, inspect, and resume scenarios.
