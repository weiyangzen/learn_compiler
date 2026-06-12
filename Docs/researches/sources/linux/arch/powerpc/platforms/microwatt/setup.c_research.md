# Research: sources/linux/arch/powerpc/platforms/microwatt/setup.c

## Purpose
Defines the Microwatt machine descriptor and board-wide initialization flow. It handles interrupt setup, OF population, optional SMP startup, RNG enablement, and the idle path.

## Important APIs/Data Structures
Implements `microwatt_init_IRQ()`, `microwatt_populate()`, `microwatt_probe()`, `microwatt_setup_arch()`, `microwatt_idle()`, and `define_machine(microwatt)`. It also installs a `machine_arch_initcall` for default OF platform population.

## Control Flow
Probe runs early and, when SMP is enabled, calls `microwatt_init_smp()` so other CPUs can be started. Later setup enables the Microwatt RNG path, IRQ initialization delegates to `xics_init()`, OF devices are populated through the machine arch initcall, and the idle hook executes `wait` after preparing for irq-off idle.

## Dependencies
Depends on OF platform probing, XICS interrupt support, the shared declarations in `microwatt.h`, and generic idle preparation helpers. It also uses `udbg_progress` for platform progress output.

## Integration Points
This file is the hub for the Microwatt directory: it calls into `rng.c`, optionally into `smp.c`, and supplies the machine descriptor consumed by the generic PowerPC boot path. It also relies on Kconfig selecting the XICS stack it expects.

## Risks
Microwatt idle behavior is intentionally minimal and assumes the `wait` instruction and irq-off idle preparation are sufficient for the SoC. The board file also contains little fallback logic, so failures in XICS or SMP setup surface quickly as boot-time problems.

## Test/Build Signals
Build signal is successful registration of the `microwatt` machine and OF initcall. Runtime signal is proper machine probing, XICS interrupt bring-up, OF child population, RNG activation, and entry into the platform idle loop without hangs.
