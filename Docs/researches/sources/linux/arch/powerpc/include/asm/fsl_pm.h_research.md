# Research: sources/linux/arch/powerpc/include/asm/fsl_pm.h

## Purpose
Defines the Freescale/QorIQ platform power-management callback contract. It centralizes sleep-state identifiers and the operations a platform must provide to enter, exit, and coordinate low-power states.

## Important APIs/Data Structures
- Power-state constants include `E500_PM_*`, `PLAT_PM_*`, `FSL_PM_SLEEP`, and `FSL_PM_DEEP_SLEEP`.
- `struct fsl_pm_ops` is the core interface, with hooks for IRQ masking, CPU state transitions, sleep entry, timebase freeze, IP-block power control, and supported-mode discovery.
- `qoriq_pm_ops` exports the active platform implementation.
- `fsl_rcpm_init()` initializes the RCPM layer.

## Control Flow
- Generic power-management code queries `qoriq_pm_ops` for supported modes.
- Entering a sleep state involves masking wake-relevant interrupts, possibly freezing the timebase, transitioning CPUs, and invoking `plat_enter_sleep()`.
- Resume paths reverse those steps via the paired exit/unmask callbacks.

## Dependencies
- The interface expects IRQ, SMP, and platform-sleep code to agree on CPU numbering and state IDs.

## Integration Points
- RCPM, MPIC, secondary CPU bring-up, and board-specific sleep code all attach through this ops table.
- IP-block retention policy is delegated through `set_ip_power()`.

## Risks
- Incorrect callback sequencing can hang secondary CPUs or lose wakeup events.
- Timebase freeze and deep-sleep retention are platform-specific and difficult to validate without hardware.

## Test/Build Signals
- Build coverage comes from QorIQ/FSL power-management configurations.
- Runtime testing needs suspend/resume, idle-state transitions, and secondary-CPU bring-up after low-power entry.
