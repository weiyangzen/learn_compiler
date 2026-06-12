# Research: sources/linux/kernel/power/poweroff.c

## Purpose
`poweroff.c` adds a SysRq handler for graceful system poweroff through the kernel PM/reboot path.

## Important APIs/Data Structures
- `do_poweroff()` is a workqueue callback that calls `kernel_power_off()`.
- `poweroff_work` is a statically declared work item.
- `handle_poweroff()` schedules that work on the first online CPU.
- `sysrq_poweroff_op` registers the `SysRq-o` handler with help text, action text, and `SYSRQ_ENABLE_BOOT`.
- `pm_sysrq_init()` registers the handler at subsystem init time.

## Control Flow
During `subsys_initcall`, `pm_sysrq_init()` registers key `o` with the SysRq core. When the user invokes SysRq-o, `handle_poweroff()` schedules `poweroff_work` on `cpumask_first(cpu_online_mask)`. The workqueue callback then calls `kernel_power_off()` outside the immediate SysRq context.

## Dependencies
- SysRq registration from `linux/sysrq.h`.
- Workqueue scheduling and online CPU masks.
- Reboot/poweroff core through `kernel_power_off()`.

## Integration Points
- Exposes the PM poweroff path through the magic SysRq interface.
- Uses the reboot subsystem rather than calling platform poweroff hooks directly.
- Schedules on the boot or first online CPU to avoid doing shutdown work directly in the key handler.

## Risks
- If no online CPU is suitable or workqueue scheduling is impaired, the handler may not reach `kernel_power_off()`.
- The handler assumes SysRq is enabled according to `SYSRQ_ENABLE_BOOT` policy.
- There is no unregister path because it is built-in init-only infrastructure.

## Test/Build Signals
- Build requires SysRq and reboot/poweroff support.
- Runtime signal is `SysRq-o` causing the normal kernel poweroff path.
- The code has no self-test; coverage comes from SysRq functional tests or manual invocation on safe test systems.
