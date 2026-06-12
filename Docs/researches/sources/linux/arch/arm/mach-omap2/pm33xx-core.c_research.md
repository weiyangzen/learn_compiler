# Research: sources/linux/arch/arm/mach-omap2/pm33xx-core.c

## Purpose
Implements AM33xx and AM43xx core PM integration, covering suspend platform-data callbacks, limited CPU-idle plumbing, powerdomain preparation, and wakeup-M3-aware idle-state discovery.

## Important APIs/Data Structures
- `struct am33xx_pm_platform_data am33xx_ops` and `am43xx_ops` define callback tables handed to the `pm33xx` platform device.
- `struct amx3_idle_state` stores per-idle-state `wfi_flags`.
- Key entry points are `amx3_common_pm_init()` and the cpuidle method declarations for `"ti,am3352"` and `"ti,am4372"`.

## Control Flow
- `amx3_common_pm_init()` picks the SoC-specific callback table, registers a `pm33xx` platform device carrying that table, and initially blocks system suspend until the PM firmware/driver stack is ready.
- Suspend init paths (`am33xx_suspend_init()` / `am43xx_suspend_init()`) look up required powerdomains and clockdomains, optionally map the SCU on AM43xx, and set the shared `idle_fn`.
- Suspend entry flows call common pre/post hooks, then use `cpu_suspend()`; AM43xx additionally coordinates secure-world suspend/resume and SCU power modes.
- `amx3_idle_init()` parses CPU idle states from DT and records whether wakeup-M3/cache-flush flags are needed; `amx3_idle_enter()` dispatches to `idle_fn`.

## Dependencies
- Depends on cpuidle, suspend, CPU/SCU helpers, wakeup-M3 IPC, DT parsing, secure monitor hooks, powerdomain/clockdomain APIs, and SRAM PM data structures.

## Integration Points
- Bridges mach-omap2 platform PM to the `pm33xx` driver and firmware stack.
- Uses powerdomain APIs from `powerdomain.c` and common suspend glue from `pm.c`.
- Integrates with device tree CPU idle-state descriptions.

## Risks
- Suspend support is split across firmware, secure side, and platform device callbacks, so incomplete platform setup results in intentionally blocked suspend.
- The file contains platform-specific workarounds such as the GFX_L4LS wakeup hack and AM43xx restore hack, which are fragile but necessary.
- A visible duplicated `else` in `amx3_get_sram_addrs()` is a maintenance smell and suggests this code path deserves scrutiny when touched.

## Test/Build Signals
- Build signal is successful compilation with AM33xx/AM43xx PM and cpuidle support enabled.
- Runtime signals are correct creation of the `pm33xx` platform device, working suspend/resume with wakeup-M3 firmware, and valid cpuidle state selection from DT.
