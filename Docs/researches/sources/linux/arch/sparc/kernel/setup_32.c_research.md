# Research: sources/linux/arch/sparc/kernel/setup_32.c

## Purpose
This file performs SPARC32 early boot and architecture setup. It initializes PROM interaction, parses boot switches, identifies the CPU model, patches instruction sequences for that CPU, loads the MMU, establishes memory bounds, configures root-device and debugger behavior, and registers per-CPU topology metadata.

## Important APIs/Data Structures
- Early boot hooks: `sparc32_start_kernel()`, `setup_arch()`.
- PROM helpers: `prom_sync_me()`, `prom_early_console`.
- Boot parsing: `process_switch()`, `boot_flags_init()`, `boot_flags`, `cmdline_memory_size`.
- Runtime patching: `struct cpuid_patch_entry`, `per_cpu_patch()`, `struct leon_1insn_patch_entry`, `leon_patch()`.
- Misc hooks: `sun_do_break()`, `topology_init()`, `arch_cpu_finalize_init()`.

## Control Flow
`sparc32_start_kernel()` runs before most kernel infrastructure exists: it initializes PROM, identifies the CPU model from `cputypval`, applies LEON-specific one-instruction patching, and enters `start_kernel()`. Later, `setup_arch()` installs the trap table pointer, obtains and parses boot args, registers the PROM early console, logs the architecture type, initializes IDPROM/MMU state, scans PROM memory banks to derive `phys_base` and highest physical address, configures root-device and ramdisk values, installs the PROM sync callback, optionally syncs traps with KADB, runs CPU-model-specific runtime patching, initializes paging, and seeds the possible CPU map. `prom_sync_me()` temporarily repoints `%tbr`, prints memory/debug information, and issues `ksys_sync()` when not on the idle task. `sun_do_break()` flushes user windows and enters the PROM command line when Stop-A is enabled. `topology_init()` counts present CPUs through PROM instance lookup and registers per-CPU devices.

## Dependencies
- PROM and ROM vector interfaces.
- MMU and trap-base setup helpers.
- CPU-model globals like `sparc_cpu_model`, `cputypval`, and linker-defined patch ranges.
- Root-device, initrd, and debugger hooks from generic kernel code.

## Integration Points
This file is the 32-bit counterpart to `setup_64.c`. It feeds early console and CPU-type information into the rest of the architecture, and its patch labels must match low-level assembly sites such as those in trap-return code. `setup.c` exposes some of its policy variables (`stop_a_enabled`, `reboot_command`) through sysctl.

## Risks
Early-boot code here runs before the system is fully initialized and can only rely on PROM and very low-level facilities. Mistakes in runtime patching, memory-bank parsing, or MMU loading are catastrophic. The PROM sync hook is even commented as “badly broken,” which signals historical fragility in that path.

## Test/Build Signals
Build signals include linker-provided patch sections and `subsys_initcall(topology_init)`. Runtime signals are early boot logs such as `ARCH: SUN4M`/`SUN4D`/`LEON`, successful MMU bring-up, working Stop-A entry into PROM, and correctly registered CPUs in `/sys/devices/system/cpu`.
