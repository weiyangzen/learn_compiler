# Research: sources/gcc/libphobos/libdruntime/config/mips/switchcontext.S

## Purpose
This file provides MIPS fiber context switching for both O32 and 64-bit ABIs, preserving the callee-saved CPU state required to suspend and resume a D fiber.

## Important APIs/data structures
- Exported symbol: `fiber_switchContext`.
- ABI-specific code paths for `_MIPS_SIM == _ABIO32` and `defined(__mips64) && _MIPS_SIM == _ABI64`.
- Saved state includes GPRs (`s0-s8`, `gp`, `fp`/`ra` depending on ABI) and optional floating-point registers when `__mips_hard_float` is enabled.

## Control flow
- Allocates a register-save frame on the current stack, stores FP registers and return address below the exposed stack region to avoid GC scanning, then saves callee-saved GPRs.
- Writes the old stack pointer via `$a0`, switches to the new stack from `$a1`, restores the new context’s saved FP/GPR state, reclaims the save frame, and returns through `jr $ra`.

## Dependencies
- Includes `../common/threadasm.S`.
- Depends on MIPS ABI macros, hard-float configuration, and assembler support for the chosen ABI.

## Integration points
- Selected by `DRUNTIME_CPU_MIPS`.
- Replaces the generic `swapcontext` path for MIPS targets with an inlined assembly implementation.

## Risks
- O32 and ABI64 stack layouts differ materially; any higher-level code preparing initial fiber stacks must honor the right variant.
- Hard-float save areas use offset math (`BELOW`) to hide registers from the GC, which is easy to break during maintenance.
- Unsupported ABIs are simply not covered, so porting to new MIPS variants would require new branches.

## Test/build signals
- Build-time macros choose the active code path; unsupported combinations compile to no implementation.
- `.cfi_startproc` usage indicates at least baseline unwinder awareness for the hand-written assembly.
