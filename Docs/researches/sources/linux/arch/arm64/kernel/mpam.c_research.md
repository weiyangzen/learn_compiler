# Research: sources/linux/arch/arm64/kernel/mpam.c

## Purpose
Provides a small arm64 integration layer for MPAM system-register state and Linux MPAM requestor registration.

## Important APIs/Data Structures
Defines the static key `mpam_enabled`, per-CPU defaults/current values `arm64_mpam_default` and `arm64_mpam_current`, the global default `arm64_mpam_global_default`, and registers the CPU-PM notifier `mpam_pm_nb` through `arm64_mpam_register_cpus()`.

## Control Flow
On `CPU_PM_EXIT`, the notifier restores MPAM-related EL1 registers from the per-CPU saved current value, including SME-partition fields when SME exists, and reenables MPAM before restoring `SYS_MPAM0_EL1`. Early init reads `SYS_MPAMIDR_EL1`, extracts supported PARTID/PMG ranges, registers the notifier, and announces the requestor limits to the generic MPAM layer if MPAM is supported.

## Dependencies
Depends on arm64 MPAM sysreg definitions, generic `linux/arm_mpam.h`, CPU PM notifiers, static keys, per-CPU storage, and the SME feature test.

## Integration Points
Acts as the arm64 CPU-side bridge to the generic MPAM subsystem, ensuring EL1 MPAM state survives low-power exits and that Linux knows the hardware requestor limits.

## Risks
The file is short but register sequencing matters: after CPU power events it intentionally avoids the normal thread-switch helper because the hardware value changed asynchronously. Any mismatch between saved per-CPU state and restored registers can affect partitioning or monitoring behavior globally.

## Test/Build Signals
The main build/runtime signal is the `arch_initcall(arm64_mpam_register_cpus)` registration; no explicit logging is emitted here.
