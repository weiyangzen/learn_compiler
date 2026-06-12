# Research: sources/linux/arch/powerpc/kernel/ppc_save_regs.S

## Purpose
This assembly file implements `ppc_save_regs`, a low-level helper that snapshots the current PowerPC register state into a `pt_regs`-shaped buffer for debugging, tracing, or crash-reporting consumers.

## Important APIs/Data Structures
- Global symbol `_GLOBAL(ppc_save_regs)`.
- `struct pt_regs` field offsets from `asm/ptrace.h` / `asm/asm-offsets.h`: `GPR*`, `_LINK`, `_NIP`, `_MSR`, `_CTR`, `_XER`, `_CCR`, `_TRAP`, `ORIG_GPR3`, and on PPC64 `SOFTE`.
- Macros from `asm/ppc_asm.h` / `asm/asm-compat.h`:
  - `PPC_STL`, `PPC_LL`
  - `SAVE_GPRS()`
  - ABI-dependent frame/register helpers.

## Control Flow
- The routine first adjusts `r3` backward by `STACK_INT_FRAME_REGS` so the caller-provided pointer can be treated as the base of a `pt_regs` frame.
- It stores GPR0 explicitly, then:
  - on PPC32 uses `stmw r2,...`
  - on PPC64 uses `SAVE_GPRS(2, 31, r3)` and captures `PACAIRQSOFTMASK` into `SOFTE`.
- It stores the current stack pointer in `GPR1`.
- It loads the caller frame pointer from `0(r1)`, fetches the saved LR from that caller frame into `_LINK`, and stores the current LR into `_NIP`.
- It then snapshots MSR, CTR, XER, CR, zeros `_TRAP`, zeros `ORIG_GPR3`, and returns.

## Dependencies
- PowerPC calling convention and stack-frame layout, including `LRSAVE` and `STACK_INT_FRAME_REGS`.
- PACA soft-interrupt state on PPC64.
- Consumers expecting a partially reconstructed `pt_regs` image rather than a true exception frame.

## Integration Points
- Used wherever the kernel wants an approximate register dump outside normal exception entry, likely for diagnostics or stack-walking support.
- Produces data compatible with common PowerPC register-printing code in `process.c`.

## Risks
- The file explicitly documents that it does not reconstruct the caller's caller accurately because the immediate caller's prologue has already run.
- `_NIP` is filled from the current LR rather than a true saved PC from exception state, so consumers must treat it as advisory.
- Correctness depends on ABI-specific frame layout; any mismatch in offsets would corrupt the saved snapshot.

## Test/Build Signals
- Build signals: standalone assembly global symbol with no conditional registration machinery.
- Functional signals:
  - register dumps produced from this helper should show plausible GPR/MSR/CTR/XER/CCR state
  - PPC32 and PPC64 builds exercise different save paths and should both assemble cleanly.
