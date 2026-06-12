# Research: sources/linux/arch/powerpc/platforms/83xx/suspend.c

## Purpose
This file provides MPC83xx suspend support, handling both standby and, on supported parts, deep sleep. It also contains the PCI-agent coordination path that can trigger suspend in response to PMC state changes rather than only via user-initiated PM entry.

## Important APIs/Data Structures
`struct mpc83xx_pmc`, `struct mpc83xx_clock`, `struct mpc83xx_syscr`, and `struct mpc83xx_saved` model the power-management, clock, and system-control registers. Global state includes `has_deep_sleep`, `deep_sleeping`, `pmc_regs`, `clock_regs`, `syscr_regs`, `is_pci_agent`, `wake_from_pci`, and `pci_pm_state`. The platform hooks are packaged in `mpc83xx_suspend_ops`.

## Control Flow
`pmc_probe()` matches the PMC compatible string, determines whether deep sleep is supported, maps PMC and clock resources, optionally maps SYSCR, requests the PMC IRQ, detects whether the board is a PCI agent, and registers suspend ops. `mpc83xx_suspend_begin()` records standby vs deep-sleep intent. `mpc83xx_suspend_enter()` optionally arms PME handling for PCI-driven wake races, programs low-power mode, then either enters deep sleep through `mpc83xx_enter_deep_sleep()` with register save/restore or enters simple standby through `mpc6xx_enter_standby()`. The PMC IRQ handler acknowledges events and can update PCI agent state, waking a background thread that translates PMC state changes into `pm_suspend()` calls.

## Dependencies
Depends on OF platform binding, IRQ handling, wait queues, freezer-aware kthreads, low-level standby/deep-sleep assembly, and FSL SoC helpers like `get_immrbase()`.

## Integration Points
Built as a `builtin_platform_driver` that activates when a matching PMC node is present. Deep-sleep-specific logic integrates with `suspend-asm.S`, and PCI-agent mode integrates PMC state transitions with the generic suspend core.

## Risks
There are explicit race concerns between PCI-agent-triggered suspend and userspace-driven suspend. The code also depends on exact PMC/clock/SYSCR resource ordering and on the board’s role as PCI host vs agent.

## Test/Build Signals
Build signals are successful platform-driver registration and linkage to deep-sleep assembly. Runtime signals include correct PMC IRQ handling, suspend-op registration, and successful standby/deep-sleep entry from both userspace and PCI-agent-triggered paths.
