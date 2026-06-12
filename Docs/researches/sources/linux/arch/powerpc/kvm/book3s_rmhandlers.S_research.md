# Research: sources/linux/arch/powerpc/kvm/book3s_rmhandlers.S

## Purpose
This file provides the low-physical-memory interrupt trampolines used by Book3S PR KVM. Its main job is to detect whether an exception came from a KVM guest or ordinary Linux execution, preserve minimal scratch state, and route guest exceptions into the common KVM segment/exit trampoline.

## Important APIs/Data Structures
- Macro-generated trampoline entry points:
  - `kvmppc_trampoline_<interrupt>`
- Shared labels:
  - `kvmppc_handler_skip_ins`
  - `kvmppc_entry_trampoline`
- Key external dependency included at the end:
  - `book3s_segment.S`
- Scratch and guest-state storage rely on:
  - SPRG scratch registers
  - PACA/current thread fields
  - `HSTATE_*` fields in the shadow-vCPU/PACA state

## Control Flow
- `INTERRUPT_TRAMPOLINE intno` expands into one low-memory handler per interrupt class.
- Each trampoline:
  - saves `r13` and `r12` into SPRG scratch registers,
  - checks `THREAD_KVM_SVCPU` to decide whether the fault originated from a guest-backed thread,
  - if not in guest mode, restores scratch state and jumps back to the normal Linux resume handler,
  - if in guest mode, records the interrupt number in `r12` and branches into `kvmppc_handler_trampoline_exit` from `book3s_segment.S`.
- `kvmppc_handler_skip_ins` is a special fast path used when the guest mode state says "skip the faulting instruction":
  - increments `SRR0` by 4,
  - restores CR, `r12`, and `r13`,
  - returns directly with `rfi`.
- `kvmppc_entry_trampoline` is the real-mode call entry:
  - converts the high-memory `kvmppc_handler_trampoline_enter` address to real mode,
  - strips IR/DR from the current MSR for low-memory execution,
  - sets SRR0/SRR1 and returns into the shared segment trampoline.

## Dependencies
- Depends on low-level PowerPC assembly conventions, exception vectors, PACA/thread layout, and `kvm_asm.h` offsets.
- Includes `book3s_segment.S`, which supplies the shared enter/exit machinery after low-memory handoff.
- Uses separate 32-bit and 64-bit control-flow details under architecture guards.

## Integration Points
- These trampolines are the first code reached when an exception hits while a PR guest is active in low-memory execution mode.
- They connect the hardware exception vector world to the higher-level guest-state save/restore logic in `book3s_segment.S` and eventually `book3s_interrupts.S`/`book3s_pr.c`.
- The "skip instruction" mode is used by quick fault-recovery paths such as instruction fetch during last-instruction probing.

## Risks
- This code depends on exact low-memory placement and exact scratch-register conventions; mistakes here usually crash the whole host path, not just the guest.
- It assumes prefixed instructions are not in play for the skip path, since `SRR0` is always advanced by 4 bytes.
- Guest-vs-host discrimination depends on thread/PACA bookkeeping being correct at interrupt time; stale `THREAD_KVM_SVCPU` or `HSTATE_IN_GUEST` values would misroute exceptions.

## Test/Build Signals
- Build success depends on PowerPC low-level exception support and the shared segment trampoline assembling correctly.
- Runtime correctness is signaled by the ability to take guest-originated exceptions without falling back to Linux handlers, while still leaving ordinary host exceptions untouched.
- Failures usually present as broken guest exits, incorrect instruction skipping, or host faults while taking guest exceptions.
