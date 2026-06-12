# Research: sources/linux/init/main.c

## Purpose
`main.c` is the central Linux boot orchestration file. It parses boot parameters, initializes core kernel subsystems in strict order, spawns PID 1 and `kthreadd`, runs initcalls, waits for initramfs, opens the initial console, and finally executes the selected userspace init.

## Important APIs/Data Structures
Major externally visible symbols include `start_kernel()`, `do_one_initcall()`, `console_on_rootfs()`, `system_state`, `loops_per_jiffy`, `reset_devices`, `saved_command_line`, and `envp_init`. Boot argument state is held in `boot_command_line`, `static_command_line`, `extra_command_line`, `extra_init_args`, `argv_init`, `envp_init`, `execute_command`, and `ramdisk_execute_command`. Initcall ordering uses `initcall_levels[]` and `initcall_level_names[]`.

## Control Flow
`start_kernel()` performs early CPU, memory, security, command-line, scheduler, IRQ, timer, RCU, random, console, VFS, namespace, and cgroup setup, then calls `rest_init()`. `rest_init()` creates the kernel init thread and `kthreadd`, transitions to scheduler state, and enters the boot CPU idle loop. `kernel_init()` waits for `kthreadd`, runs `kernel_init_freeable()`, synchronizes async init work, frees init memory, marks read-only mappings, and tries `/init`, `init=`, configured default init, and standard init paths.

## Dependencies
This file ties together most early kernel subsystems: arch setup, memblock, bootconfig, parameter parsing, scheduler, RCU, workqueues, IRQs, timekeeping, random, security, VFS, proc, namespace, SMP, KUnit, initramfs, and module/initcall infrastructure.

## Integration Points
Bootconfig can add kernel and init arguments before command-line parsing. `wait_for_initramfs()` from `initramfs.c` is called before `console_on_rootfs()` and namespace preparation. Initcalls from all linked subsystems are invoked through `do_initcalls()`, with blacklist and tracing support. KUnit is run before rootfs console setup.

## Risks
Ordering is the dominant risk: many calls require interrupts disabled/enabled, allocators initialized, timekeeping live, or scheduler state transitions complete. Boot parameter parsing mutates buffers in place and controls panic paths for too many init/env args. Initcall imbalance handling must restore preempt/IRQ state after buggy initcalls. Failure to run a userspace init ends in panic.

## Test/Build Signals
Boot success is the primary integration signal. `initcall_debug`, tracepoints, unknown-parameter logging, KUnit execution, console output, and panic messages provide diagnostics. Build behavior varies heavily with `CONFIG_BOOT_CONFIG`, `CONFIG_BLK_DEV_INITRD`, `CONFIG_SMP`, `CONFIG_RANDOMIZE_KSTACK_OFFSET`, strict RWX options, KUnit, tracepoints, and Kallsyms.
