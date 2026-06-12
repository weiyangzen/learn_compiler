# Research: sources/linux/arch/sh/kernel/reboot.c

## Purpose
Implements SH machine restart, shutdown, halt, and optional crash-shutdown dispatch.

## Important APIs/Data Structures
- Key functions: `watchdog_trigger_immediate()`, `native_machine_restart()`, `native_machine_shutdown()`, `native_machine_power_off()`, `native_machine_halt()`, `machine_power_off()`, `machine_shutdown()`, `machine_restart()`
- Exported symbols: `pm_power_off`

## Control Flow
machine_ops holds the active architecture methods. native_machine_restart() disables interrupts, flushes TLB state, tries an address-error reset path, falls back to the watchdog, and finally sleeps forever if reset never happens. native_machine_shutdown() stops peer CPUs, native_machine_power_off() delegates to generic power-off, and native_machine_halt() stops both other CPUs and the current CPU. Public machine_* wrappers call through machine_ops.

## Dependencies
- Included headers indicate dependencies on `linux/pm.h`, `linux/kexec.h`, `linux/kernel.h`, `linux/reboot.h`, `linux/module.h`, `asm/watchdog.h`, `asm/addrspace.h`, `asm/reboot.h`, `asm/tlbflush.h`, `asm/traps.h`.

## Integration Points
Connects generic reboot/poweroff code to SH watchdog, trap, SMP stop, and kexec crash-shutdown support. The exported pm_power_off hook allows platform code to install a final power-off implementation.

## Risks
Restart code is a last-resort path with no recovery. If both the address-error reset and watchdog path fail, the CPU loops in sleep. Incorrect interaction with SMP shutdown can also leave peer CPUs running during a reboot or halt sequence.

## Test/Build Signals
- Build signals are the exported pm_power_off symbol and machine_ops initialization, with crash hooks gated by CONFIG_KEXEC_CORE. Runtime signals are successful restart, halt, poweroff, and crash-shutdown behavior on SH hardware.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
