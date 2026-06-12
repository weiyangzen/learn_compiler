# Research: sources/linux/arch/arm/kernel/reboot.c

## Purpose
This file provides common ARM reboot, halt, poweroff, shutdown, and soft-restart logic.

## Important APIs/data structures
- `soft_restart()` and `_soft_restart()`: coordinated single-CPU reset helpers.
- `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, `machine_restart()`: architecture hooks used by generic reboot flows.
- Internal helper `__soft_restart()`.
- Global callback `pm_power_off`.
- Shared temporary reset stack `soft_restart_stack`.

## Control flow
`soft_restart()` decides whether the last CPU can also disable outer cache and then funnels into `_soft_restart()`. `_soft_restart()` disables IRQ/FIQ, optionally disables outer cache, then switches to a dedicated stack via `call_with_stack()` and runs `__soft_restart()`.

`__soft_restart()` rebuilds reboot-safe mappings, flushes caches, disables CPU caching, resolves the identity-mapped `cpu_reset` entry via `virt_to_idmap()`, and jumps there. It assumes no return.

The machine-level hooks stop or remove secondary CPUs first: `machine_shutdown()` uses hotplug shutdown, halt/poweroff send stop IPIs and then spin or call `do_kernel_power_off()`, and restart sends stop IPIs before invoking `do_kernel_restart()` and timing out into a halt loop if restart fails.

## Dependencies
- Generic reboot and CPU management code from `<linux/reboot.h>` and `<linux/cpu.h>`.
- ARM reboot/idmap/cache helpers from `<asm/idmap.h>`, `<asm/cacheflush.h>`, `<asm/system_misc.h>`, and local `"reboot.h"`.

## Integration points
- Used by the generic reboot framework on ARM.
- `setup.c` can register machine-specific restart notifiers that ultimately land in platform restart functions.
- `stacktrace.c` references `call_with_stack()` semantics for stack switching.

## Risks
- Reset sequencing is extremely platform-sensitive; stale caches or wrong mappings can wedge reboot.
- SMP restart semantics require all secondary CPUs to stop, or the new kernel/reset path can race with old execution.
- `pm_power_off` is a raw function pointer and depends on platform setup elsewhere.

## Test/build signals
- Runtime validation includes successful halt/poweroff/restart behavior and absence of `Reboot failed -- System halted`.
- Soft restart paths are exercised by platforms using `soft_restart()` as the machine restart hook or by kexec-style reset transitions.
