# Research: sources/gcc/libphobos/libdruntime/config/powerpc/switchcontext.S

## Purpose
This file implements PowerPC fiber context switching for non-Darwin 32-bit PowerPC and for Darwin/macOS PowerPC and PPC64, including unwind metadata for the Mach-O variants.

## Important APIs/data structures
- Exported symbol: `fiber_switchContext`.
- Non-Darwin path preserves LR, CR, GPRs `r11`, `r13-r31`, and FPRs `f14-f31`.
- Darwin path uses macro-parameterized `LD/ST/STU/SZ` definitions for 32-bit vs 64-bit, with optional but disabled vector save logic via `SAVE_VECTORS`.

## Control flow
- All variants save linkage state and callee-saved registers, store the old stack pointer into the caller-provided slot, then switch to the new context and restore state before `blr`.
- Darwin relies on the red zone to stage saves before stack adjustment; optional vector-save logic shows how Altivec state would be preserved if enabled.
- The Mach-O path also emits a minimal `__eh_frame` record so unwinding knows the function boundary even though it does not describe every stack transition.

## Dependencies
- Includes `../common/threadasm.S`.
- Depends on PowerPC ABI conventions, Darwin red-zone semantics, and target macros like `__PPC64__` and `__MACH__`.

## Integration points
- Selected by `DRUNTIME_CPU_POWERPC`.
- Provides the low-level fiber swap primitive used by druntime on PowerPC-family systems without depending on `swapcontext`.

## Risks
- The file contains multiple ABI/OS personalities in one source, making regressions easy when editing one branch.
- Darwin comments note missing full unwind frame support and uncertainty about `vsave`, which are explicit maintenance concerns.
- `SAVE_VECTORS` is disabled; code using vector registers across fiber switches could be at risk if ABI expectations evolve.

## Test/build signals
- Separate branches for Mach-O vs non-Mach-O show platform-specific runtime behavior is intentional.
- Presence of generated `__eh_frame` records on Darwin is a strong signal that debugger/unwinder behavior has been a real issue here.
