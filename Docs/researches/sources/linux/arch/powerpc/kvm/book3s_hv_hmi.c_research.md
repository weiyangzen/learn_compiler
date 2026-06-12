# Research: sources/linux/arch/powerpc/kvm/book3s_hv_hmi.c

## Purpose

`book3s_hv_hmi.c` provides small synchronization helpers for Hypervisor Maintenance Interrupt handling on systems where KVM guests and host threads must coordinate around timebase resynchronization and guest exit state, especially on older subcore-based CPUs.

## Important APIs And Data Structures

- `wait_for_subcore_guest_exit()`: waits until sibling subcores report they are no longer in guest mode.
- `wait_for_tb_resync()`: waits until the shared timebase resync request flag clears.
- `local_paca->sibling_subcore_state`: the key shared structure, containing `in_guest[]` flags and a `flags` bitmap.
- `CORE_TB_RESYNC_REQ_BIT`: flag bit tested by `wait_for_tb_resync()`.

## Control Flow

- Both helpers first check whether `local_paca->sibling_subcore_state` is present.
- A `NULL` pointer is treated as a fast-path exit meaning either KVM is not active yet or the system is POWER9-or-newer and does not require this coordination.
- `wait_for_subcore_guest_exit()` iterates over `MAX_SUBCORE_PER_CORE` entries and busy-waits with `cpu_relax()` until each `in_guest[i]` becomes clear.
- `wait_for_tb_resync()` busy-waits with `cpu_relax()` until the shared resync-request bit is cleared.

## Dependencies

- PowerPC PACA access via `asm/paca.h`.
- HMI-related definitions from `asm/hmi.h`.
- CPU relax and processor support from `asm/processor.h`.
- Shared sibling-subcore state layout defined elsewhere in the PowerPC KVM/HMI stack.

## Integration Points

- Intended to be called from HMI-handling paths that need to ensure all relevant threads are out of guest context before host firmware or host-side handlers adjust shared timing state.
- Uses the same sibling-subcore coordination object initialized by the HV backend for pre-POWER9 systems.

## Risks

- Both routines are pure spin loops. If the shared state is not updated correctly elsewhere, they can stall indefinitely in HMI-sensitive paths.
- The fast-path `NULL` behavior is correct only if the invariant about KVM not being loaded or POWER9+ not needing synchronization remains true.
- The code assumes shared flags are visible without additional explicit barriers beyond ordinary polling and `cpu_relax()`.

## Test/Build Signals

- The file is small and has no direct self-test hooks; correctness is inferred from successful HMI recovery and absence of hangs during timebase resync scenarios.
- The comments explicitly distinguish POWER9-or-newer behavior from older subcore-based behavior, so platform-specific runtime testing is important.
- Successful compilation depends on PACA/HMI definitions and the sibling-subcore state contract remaining consistent.
