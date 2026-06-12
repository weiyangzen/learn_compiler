# Research: sources/linux/kernel/reboot.c

## Purpose
`reboot.c` implements kernel restart, halt, poweroff, orderly shutdown/reboot, hardware-protection emergency actions, reboot syscall handling, sys-off handler registration, and reboot-related sysctl/sysfs configuration. It is the central transition path from a running kernel to restart, halt, poweroff, kexec, or hibernation.

## Important APIs/Data Structures
- Global policy/state includes `C_A_D`, `cad_pid`, `reboot_mode`, `panic_reboot_mode`, `reboot_type`, `reboot_cpu`, `reboot_force`, `reboot_default`, `poweroff_cmd`, and `system_transition_mutex`.
- `struct sys_off_handler` wraps notifier blocks for power-off/restart prepare and final actions, with mode, priority, callback data, blocking/atomic list type, and optional device owner.
- Notifier heads include `reboot_notifier_list`, `restart_handler_list`, `restart_prep_handler_list`, `power_off_prep_handler_list`, and `power_off_handler_list`.
- Public transition functions include `emergency_restart()`, `kernel_restart_prepare()`, `kernel_restart()`, `kernel_halt()`, `kernel_power_off()`, `do_kernel_restart()`, `do_kernel_power_off()`, and `migrate_to_reboot_cpu()`.
- Registration APIs include `register_reboot_notifier()`, `devm_register_reboot_notifier()`, `register_restart_handler()`, `register_sys_off_handler()`, `devm_register_sys_off_handler()`, `devm_register_power_off_handler()`, `devm_register_restart_handler()`, and platform power-off helpers.
- User and async entry points include `SYSCALL_DEFINE4(reboot)`, `ctrl_alt_del()`, `orderly_poweroff()`, `orderly_reboot()`, and `__hw_protection_trigger()`.

## Control Flow
Clean restart begins with `kernel_restart()`: it calls reboot notifiers, sets `system_state`, disables usermode helpers, shuts down devices, runs restart-prepare handlers, migrates to the configured reboot CPU, shuts down syscore, dumps shutdown kmsg, and calls `machine_restart()`. Halt and poweroff follow the same shape through `kernel_shutdown_prepare()`, CPU migration, syscore shutdown, kmsg dump, then `machine_halt()` or `machine_power_off()`.

The reboot syscall validates `CAP_SYS_BOOT`, magic values, and PID namespace handling. It serializes transitions with `system_transition_mutex`, maps poweroff to halt if no poweroff path exists, and dispatches commands for restart, halt, poweroff, restart-with-command, kexec, hibernation, or Ctrl-Alt-Del mode changes.

The sys-off API registers callbacks into blocking prepare chains or atomic final chains depending on mode. Non-default priority registrations are unique-priority, while default-priority registrations allow multiple handlers. `do_kernel_power_off()` temporarily bridges legacy `pm_power_off` into the sys-off framework, runs power-off handlers, then unregisters the bridge.

Orderly poweroff/reboot schedule work that runs `/sbin/poweroff` or `/sbin/reboot` through `call_usermodehelper()`. If command launch fails and force is requested, the code syncs and falls back to direct kernel poweroff/restart. Hardware protection triggers schedule an emergency delayed fallback and request orderly reboot or forced poweroff only once.

Boot parameters and sysfs/sysctl handlers adjust reboot mode/type/force/cpu, hardware protection action, Ctrl-Alt-Del behavior, and the usermode poweroff command.

## Dependencies
- Architecture hooks: `machine_restart()`, `machine_halt()`, `machine_power_off()`, `machine_emergency_restart()`, and architecture-specific reboot mode/type interpretation.
- Kernel subsystems: notifiers, device shutdown, syscore shutdown, kmsg dump, CPU hotplug, scheduler affinity, usermode helpers, kexec, hibernation, PID namespaces, capabilities, workqueues, delayed work, sysfs, and sysctl.
- Optional configuration paths include `CONFIG_KEXEC_CORE`, `CONFIG_HIBERNATION`, `CONFIG_SYSFS`, `CONFIG_SYSCTL`, `CONFIG_X86`, `CONFIG_SMP`, and ARM default reboot mode handling.

## Integration Points
- Drivers and platform code register restart/poweroff handlers and reboot notifiers here.
- The syscall layer exposes `reboot(2)` commands to privileged users and containers through PID namespace mediation.
- Keyboard Ctrl-Alt-Del handling calls `ctrl_alt_del()` from interrupt context, which defers restart to workqueue if enabled.
- Thermal and hardware-protection users call `__hw_protection_trigger()` to initiate orderly shutdown with an emergency fallback.
- `/sys/kernel/reboot/*` and `/proc/sys/kernel/*` controls provide runtime reboot policy configuration.

## Risks
- Transition paths are global and destructive; missing `system_transition_mutex` coverage can race concurrent reboot/poweroff/kexec/hibernate requests.
- Final restart and poweroff handlers run in atomic notifier chains and are expected to act immediately; sleeping callbacks would be unsafe.
- `pm_power_off` legacy bridging can conflict with newer sys-off handlers if conversion assumptions are wrong.
- Usermode orderly shutdown depends on `/sbin/poweroff` or `/sbin/reboot`; fallback behavior must avoid deadlock after helpers are disabled.
- Reboot CPU selection and CPU hotplug interactions are architecture-sensitive and must ensure the target CPU is online.
- Hardware protection uses a one-shot atomic gate, so later triggers with shorter deadlines are intentionally ignored.

## Test/Build Signals
- Build coverage should include x86 and non-x86, SMP and UP, sysfs/sysctl, kexec, hibernation, and legacy `pm_power_off` configurations.
- Unit-style tests can validate sys-off registration priority, duplicate non-default priority rejection, and devm cleanup.
- Runtime smoke tests should verify sysfs reboot mode/type/cpu/force parsing, sysctl `poweroff_cmd`, and Ctrl-Alt-Del toggling.
- Platform tests must verify registered restart/poweroff handlers are invoked in priority order and that fallback-to-halt message appears when no poweroff handler exists.
- Hardware protection tests should cover orderly path, delayed forced fallback, and one-shot suppression of repeated triggers.
