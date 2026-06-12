# Research: sources/linux/arch/sparc/kernel/leon_pmc.c

## Purpose
This file installs a LEON-specific `cpu_idle()` power-management hook. It selects either a normal sleep instruction path or a fixup variant for systems whose hardware needs an extra non-cacheable access after entering sleep.

## Important APIs and Data Structures
- Static allowlist `pmc_leon_fixup_ids[]` of system IDs requiring the fixup path.
- Decision helper `pmc_leon_need_fixup()`.
- Idle callbacks `pmc_leon_idle_fixup()` and `pmc_leon_idle()`.
- Installer `leon_pmc_install()`.

## Control Flow
At `late_initcall()` time, `leon_pmc_install()` checks whether the CPU model is `sparc_leon`. If so, it inspects `amba_system_id`, chooses the appropriate idle handler, assigns `sparc_idle`, and logs initialization. The normal handler simply enables interrupts, emits `wr %g0, %asr19`, and disables interrupts again. The fixup handler surrounds the same sleep instruction with a read from a non-cacheable APB address using bypass ASI to avoid problematic post-sleep behavior on listed systems.

## Dependencies
- LEON/AMBA global identifiers such as `amba_system_id` and `leon3_irqctrl_regs`.
- CPU model and idle callback globals from generic SPARC power-management code.
- LEON bypass ASI constant `ASI_LEON_BYPASS`.

## Integration Points
- Overrides the architecture's `sparc_idle` function pointer rather than registering as a standalone driver.
- Relies on `leon_kernel.c` to have already discovered interrupt-controller base addresses used by the fixup handler.

## Risks
- The fixup list is static; missing a platform ID could leave affected systems with unreliable sleep behavior.
- Both handlers temporarily enable interrupts around the sleep instruction; misuse outside idle context would be unsafe.

## Test/Build Signals
- Activated by `late_initcall(leon_pmc_install)`.
- Runtime success is mainly visible through the log line and stable idle behavior on LEON hardware.
