# Research: sources/linux/arch/mips/cavium-octeon/octeon-crypto.c

## Purpose
Provides safe kernel-side acquisition and release of Octeon COP2 crypto hardware while preserving userspace and kernel COP2 state across shared use.

## Important APIs/Data Structures
- `unsigned long octeon_crypto_enable(struct octeon_cop2_state *state)`: saves current COP2 state if needed and enables COP2 access for kernel code.
- `void octeon_crypto_disable(struct octeon_cop2_state *state, unsigned long crypto_flags)`: restores or disables COP2 on exit.
- Depends on `struct octeon_cop2_state`, `current->thread.cp2`, and `KSTK_STATUS(current)`.

## Control Flow
Enable disables preemption, saves local IRQ state, sets the CU2 status bit, and then distinguishes between two cases: if userspace owns COP2 (`KSTK_STATUS(current) & ST0_CU2`), it saves the task’s COP2 state into `current->thread.cp2` and clears the task’s ownership bit; otherwise if the kernel already had CU2 enabled, it saves the current hardware state into the caller-provided stack buffer. It restores IRQ state and returns whether CU2 was previously enabled. Disable reverses the process: with interrupts disabled, it either restores the saved COP2 state when the caller previously had CU2 active or clears CU2 entirely, then reenables preemption.

## Dependencies
Uses MIPS COP2 helpers, status-register accessors, task-stack status inspection, preemption control, and local interrupt save/restore.

## Integration Points
Kernel crypto code that wants temporary direct access to Octeon acceleration hardware must bracket operations with these functions. They mediate coexistence between kernel and userspace COP2 usage.

## Risks
Callers must always pair enable/disable correctly; returning to userspace or context-switching with COP2 left in the wrong state risks corruption. The API requires the caller-supplied state buffer to live across the critical section, typically on the stack as documented.

## Test/Build Signals
There are no debug prints. Validation is behavioral: concurrent userspace and kernel COP2 operations should not corrupt each other, and preemption remains disabled only for the intended critical section.
