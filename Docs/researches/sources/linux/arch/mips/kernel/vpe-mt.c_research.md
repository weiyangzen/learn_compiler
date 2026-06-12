# Research: sources/linux/arch/mips/kernel/vpe-mt.c

## Purpose
Implements the MIPS MT VPE loader/control facility that reserves hardware VPEs/TCs for auxiliary programs, exposes a character device and sysfs controls, and starts/stops loaded VPE code.

## Important APIs/Data Structures
- Core control functions: `vpe_alloc()`, `vpe_start()`, `vpe_stop()`, `vpe_free()`, `vpe_run()`, and `cleanup_tc()`.
- Device/sysfs layer: `vpe_class`, `vpe_device`, `store_kill`, and `ntcs` attributes.
- Module lifecycle: `vpe_module_init()` and `vpe_module_exit()`.
- Hardware inventory globals: `major`, `hw_tcs`, and `hw_vpes`.

## Control Flow
- `vpe_module_init()` validates that the CPU supports MIPS MT and that kernel boot arguments reserved VPEs/TCs, registers the char device and class/device, enters MVP configuration mode, discovers hardware TCs/VPEs, allocates software `tc`/`vpe` objects for the reserved range, halts/configures each TC, and leaves the machine in a controlled state.
- `vpe_alloc()` finds an unused software VPE descriptor.
- `vpe_start()` stores the target start address and calls `vpe_run()`.
- `vpe_run()` verifies master-VPE ownership, ensures a TC is attached, enters configuration mode, writes restart/context registers, activates the TC, binds it to VPE1, configures VPE state, exits configuration mode, and notifies registered VPE listeners.
- `store_kill()` stops notifiers, frees program memory, cleans the TC, and stops/frees the VPE.
- `vpe_module_exit()` unregisters the device/class and releases any still-active VPEs.

## Dependencies
- Depends on MT control register helpers (`dmt`, `dvpe`, `settc`, `write_tc_*`, `write_vpe_*`), VPE software management helpers from `asm/vpe.h`, boot-argument-derived reservation helpers such as `vpelimit`/`aprp_cpu_index()`, and a character-device/file-ops layer defined elsewhere.

## Integration Points
- Exports `vpe_alloc`, `vpe_start`, `vpe_stop`, and `vpe_free` for other in-kernel users.
- Integrates with sysfs and a char device to let userspace or kernel helpers manage auxiliary VPE programs.
- Shares MT hardware with the SMP/MT support code, so reserved resources must remain disjoint from Linux-managed CPUs.

## Risks
- Manipulates live MT hardware state directly; incorrect TC/VPE binding or activation can hang or corrupt the system.
- Initialization assumes boot arguments reserved enough VPE/TC resources and fails hard otherwise.
- The code depends on careful transitions in and out of MVP configuration state while interrupts are masked.
- Resource-release order matters: program memory, TC cleanup, and notifier callbacks must stay consistent.

## Test/Build Signals
- `vpe_module_init()` and `vpe_module_exit()` are the lifecycle hooks.
- Exported symbols indicate intended reuse by other kernel components.
- Runtime signals include successful char-device/class registration and correct VPE start/kill behavior on MT-capable hardware.
