# Research: sources/linux/drivers/tty/sysrq.c

## Purpose

`sysrq.c` implements Linux Magic SysRq handling. It maps SysRq keys to privileged emergency/debug actions, supports runtime enable masks, accepts triggers from input devices and `/proc/sysrq-trigger`, exposes registration APIs for modules to add or remove key handlers, and installs the `kernel.sysrq` sysctl.

The file centralizes actions such as reboot, crash, sync, remount read-only, signal-all-tasks, show memory/state/registers/locks/timers, replay logs, manual OOM, thaw filesystems, unraw keyboard mode, SAK, and normalize real-time tasks.

## Important APIs/Data Structures

`sysrq_enabled` stores the current enable mask from config/sysctl, and `sysrq_always_enabled` can force availability via the `sysrq_always_enabled` setup option. `sysrq_mask()`, `sysrq_on()`, and `sysrq_on_mask()` interpret those values.

Each action is described by a `struct sysrq_key_op` with `handler`, `help_msg`, `action_msg`, and optional `enable_mask`. Static instances include `sysrq_reboot_op`, `sysrq_crash_op`, `sysrq_sync_op`, `sysrq_mountro_op`, `sysrq_showmem_op`, `sysrq_term_op`, `sysrq_kill_op`, and others gated by configuration.

`sysrq_key_table[62]` maps digits, lowercase letters, and uppercase letters to operations. `sysrq_key_table_lock` protects registration changes. RCU protects dispatchers while a handler table entry may be concurrently swapped.

`__handle_sysrq()` is the core dispatch API. `handle_sysrq()` is the exported checked-mask wrapper. `register_sysrq_key()` and `unregister_sysrq_key()` are exported module APIs for dynamic handlers.

Under `CONFIG_INPUT`, `struct sysrq_state` tracks an input handle, active Alt+SysRq chord state, pressed keys, reinjection state, and optional reset-sequence state. `sysrq_xlate[]` translates input key codes to SysRq characters.

The procfs writer `write_sysrq_trigger()` accepts direct SysRq characters; an initial underscore enables bulk processing of all following characters.

## Control Flow

Initialization occurs through `device_initcall(sysrq_init)`. It creates `/proc/sysrq-trigger` when procfs is enabled and registers the input handler if SysRq is currently enabled. Separately, `subsys_initcall(init_sysrq_sysctl)` registers the `kernel.sysrq` sysctl.

For direct kernel callers, `handle_sysrq(key)` checks whether SysRq is globally on and calls `__handle_sysrq(key, true)`. For procfs writes, `write_sysrq_trigger()` calls `__handle_sysrq(c, false)`, intentionally bypassing per-operation enable-mask checks.

`__handle_sysrq()` temporarily unsuppresses printk, enters RCU/sysrq and forced-console context, looks up the key operation, checks the enable mask when requested, prints the action or help text, exits forced-console context, invokes the handler, and restores printk suppression and RCU state.

Input handling registers an `input_handler` that filters devices with key capability. `sysrq_filter()` routes key events to `sysrq_handle_keypress()`. That state machine detects Alt+SysRq activation, suppresses the chord, translates the following key to a SysRq character, invokes `__handle_sysrq()`, and reinjects Alt+SysRq if no command key followed so normal PrintScreen behavior can continue.

The optional reset sequence tracks configured key sets through `sysrq_reset_seq[]`, device-tree `/chosen/linux,sysrq-reset-seq`, module parameters, and a timer. Pressing and holding all sequence keys triggers `orderly_reboot()` or delayed reboot handling.

Runtime enable changes go through `sysrq_toggle_support()`. It updates `sysrq_enabled` and registers or unregisters the input handler when the global on/off state changes. `sysrq_sysctl_handler()` wraps this for `/proc/sys/kernel/sysrq`.

Dynamic registration uses `__sysrq_swap_key_ops()`, which swaps a table entry only if the expected old pointer is present, then calls `synchronize_rcu()` so removed handler code is not freed while dispatch may still be using it.

## Dependencies

The file depends on scheduler/task APIs, signal delivery, reboot and emergency sync/remount helpers, printk/console controls, RCU, spinlocks, procfs, sysctl, input core, timers, workqueues, OOM handling, module parameters, device tree, and architecture register/stack dump helpers.

Configuration options materially change behavior: `CONFIG_VT` enables SAK and keyboard unraw operations, `CONFIG_SMP` enables all-CPU backtraces, `CONFIG_LOCKDEP` enables lock dumps, `CONFIG_TRACING` enables ftrace dump, `CONFIG_BLOCK` enables filesystem thaw, `CONFIG_INPUT` enables keyboard chord handling, and `CONFIG_PROC_FS` enables `/proc/sysrq-trigger`.

The public SysRq ABI depends on `linux/sysrq.h` for masks and `struct sysrq_key_op`, and on input key codes such as `KEY_SYSRQ`, `KEY_LEFTALT`, and `KEY_B`.

## Integration Points

External kernel users call `handle_sysrq()` or register custom operations with `register_sysrq_key()` and `unregister_sysrq_key()`.

User space can trigger commands by writing to `/proc/sysrq-trigger` when procfs is enabled. User space can configure runtime availability through `/proc/sys/kernel/sysrq`, which calls the sysctl handler in this file.

Input integration captures Alt+SysRq keyboard chords before normal input delivery and suppresses/reinjects events as needed.

Boot/module configuration includes the `sysrq_always_enabled` setup string, `reset_seq` parameter array, `sysrq_downtime_ms` parameter, and device-tree reset-sequence properties.

Many handlers integrate with global subsystems: VFS writeback/remount, reboot, OOM, task signal delivery, tracing, lockdep, scheduler debug, console replay, VT, and perf debug output.

## Risks

SysRq actions are intentionally powerful and can crash, reboot, kill tasks, remount filesystems, or dump sensitive state. Correct enable-mask enforcement matters, especially because `/proc/sysrq-trigger` bypasses per-operation masks by design.

Dispatch runs in unusual contexts, including hard IRQ or input filter paths. Handlers must be safe for their expected context; this file uses workqueues for operations that cannot run directly, such as manual OOM and some CPU backtrace/reinjection work.

Registration correctness depends on pointer identity and RCU grace periods. A module unregistering the wrong pointer or freeing an operation before unregister completion would be unsafe.

Input chord suppression and reinjection are subtle. Bugs can drop normal keyboard events, leak Alt/SysRq state, or trigger unintended PrintScreen/SysRq behavior.

The reset-sequence state is per-input-handle but configuration is global and versioned. Races are mitigated with version checks, but incorrect sequence parsing or stale pressed-key state can cancel or trigger resets unexpectedly.

## Test/Build Signals

Build coverage should include configurations with and without `CONFIG_INPUT`, `CONFIG_PROC_FS`, `CONFIG_VT`, `CONFIG_SMP`, `CONFIG_LOCKDEP`, `CONFIG_TRACING`, and `CONFIG_BLOCK` to exercise stubbed and real handlers.

Runtime smoke tests include reading/writing `/proc/sys/kernel/sysrq`, writing benign commands to `/proc/sysrq-trigger` such as help or loglevel, registering and unregistering a test sysrq key from a module, and verifying Alt+SysRq input handling on a keyboard-capable input device.

High-risk actions such as reboot, crash, kill-all, remount, and OOM should be tested only in controlled virtual machines. Useful log signals are action messages from `__handle_sysrq()`, correct help output for unknown keys, and absence of stuck input keys after SysRq chord cancellation/reinjection.
