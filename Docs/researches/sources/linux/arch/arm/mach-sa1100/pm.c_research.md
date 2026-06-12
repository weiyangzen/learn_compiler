# Research: sources/linux/arch/arm/mach-sa1100/pm.c

## Purpose
This file implements the SA11x0 suspend-to-RAM entry and resume restoration path at the C level. It captures a minimal set of global peripheral registers, points `PSPR` at the ARM resume trampoline, invokes `cpu_suspend()`, and restores the platform-visible state after low-power exit.

## Important APIs/Data Structures
The main entry point is `sa11x0_pm_init()`, which installs `sa11x0_pm_ops`, and the core logic lives in `sa11x0_pm_enter()`. The `sleep_save[]` array indexed by the local `enum` is the lightweight save area for GPIO and peripheral register state.

## Control Flow
Suspend entry saves GPIO and peripheral registers, clears previous reset causes, stores `cpu_resume` in `PSPR`, and calls `cpu_suspend()` with the assembly helper `sa1100_finish_suspend`. After resume it clears low-power reset state, disables interrupts at the controller level, restores the saved registers, reconstructs GPIO output state from `GPLR`, and clears the peripheral sleep-hold bit in `PSSR`.

## Dependencies
It depends on ARM suspend core helpers, the low-level assembly routine in `sleep.S`, and SA1100 register definitions from `hardware.h` and `SA-1100.h`. It also relies on device reinitialization later in resume because interrupt controller state is intentionally zeroed.

## Integration Points
This file is the platform PM policy endpoint installed through `suspend_set_ops()`. The assembly half in `sleep.S` is its main low-level partner, and board/device drivers must tolerate the register restoration and interrupt reinit model it imposes.

## Risks
The save set is intentionally minimal, so adding hardware features without updating the save/restore list can create resume-only failures. The code also assumes that resetting interrupt-controller state and reinitializing devices later is safe across all attached hardware.

## Test/Build Signals
Build success is straightforward if ARM suspend symbols and the assembly helper link. Runtime confidence requires repeated suspend/resume cycles with GPIO state preserved, wakeup working, and no post-resume interrupt or serial regressions.
