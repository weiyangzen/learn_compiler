# Research: sources/linux/arch/powerpc/kernel/setup-common.c

## Purpose
This is the shared architecture bring-up file for PowerPC. It owns common reboot/halt wrappers, CPU and machine description discovery, `/proc/cpuinfo` plumbing, panic notifiers, legacy IO probing, and the top-level `setup_arch()` sequence used by both 32-bit and 64-bit kernels.

## Important APIs/Data Structures
- Global machine descriptor state `ppc_md` and `machine_id`.
- Reboot/power APIs `machine_shutdown()`, `machine_restart()`, `machine_power_off()`, and `machine_halt()`.
- CPU topology globals such as `threads_per_core`, `threads_per_subcore`, `threads_shift`, `threads_core_mask`, and `cpu_to_phys_id`.
- `cpuinfo_op`: seq-ops implementation behind `/proc/cpuinfo`.
- `setup_arch(char **cmdline_p)`: the main architecture initialization entry point after generic kernel startup begins.

## Control Flow
- `setup_arch()` sets the command line, unflattens the device tree, initializes cache info and RTAS, checks initrd state, probes the matching machine descriptor, installs panic hooks, discovers serial ports and CPU maps, sets up memory topology, allocates PACAs/stacks, initializes MMU state, and enables security mitigations before `paging_init()`.
- `probe_machine()` iterates the linker-defined machine-description table until it finds a matching probe/compatible entry, then copies that descriptor into `ppc_md`.
- `smp_setup_cpu_maps()` walks CPU device-tree nodes, assigns logical CPU numbers, handles SMT/thread mapping, and on pSeries LPARs extends `cpu_possible_mask` from RTAS LRDR capacity.
- `show_cpuinfo()` emits per-CPU details and ends with `show_cpuinfo_summary()`.
- Panic handling is layered: fadump notification runs first, KASLR offset reporting is optional, and any platform `ppc_md.panic` callback runs last.

## Dependencies
- Open Firmware/device-tree parsing, memblock, RTAS, MMU, serial, xmon, panic notifier, and platform machine-descriptor infrastructure.
- Helper interfaces declared in `setup.h` and implemented in `setup_32.c` or `setup_64.c`.

## Integration Points
- Generic PowerPC startup reaches this file through `setup_arch()`.
- Platform-specific code plugs in through the `ppc_md` function table.
- Security setup in `security.c` is invoked from the tail of `setup_arch()`.
- RTAS, serial, xmon, MMU, and SMP setup all converge here.

## Risks
- Initialization order is critical: RTAS, machine probing, CPU maps, stack allocation, MMU setup, and mitigation patching all have dependencies on one another.
- CPU-thread assumptions are simplified to a uniform threads-per-core model.
- Legacy IO probing uses firmware heuristics that may age poorly on unusual boards.
- Panic callbacks may not return, so notifier ordering mistakes are hard to recover from.

## Test/Build Signals
- Contains `device_initcall(add_pcspkr)` and many exported symbols used across the architecture.
- Behavior is widely gated by `CONFIG_SMP`, `CONFIG_PPC64`, `CONFIG_CRASH_DUMP`, and other architecture options.
- There are no local tests; successful boot, correct `/proc/cpuinfo`, and working restart/panic behavior are the primary runtime signals.
