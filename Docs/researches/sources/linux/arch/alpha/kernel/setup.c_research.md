# Research: sources/linux/arch/alpha/kernel/setup.c

## Purpose
This is the main Alpha early-boot setup file. It discovers the firmware handoff state, parses boot arguments, selects the machine vector, initializes memory and caches, reserves standard resources, exposes CPU information, and registers a few Alpha-specific boot-time devices and panic hooks.

## Important APIs/Data Structures
The file owns several key globals: `hwrpb`, `alpha_mv`, `boot_cpuid`, `srm_hae`, cache shape variables, `alpha_using_srm`, and `vgacon_screen_info`. Major routines include `setup_arch()`, `setup_memory()`, `reserve_std_resources()`, `get_sysvec()`, `get_sysvec_byname()`, `determine_cpu_caches()`, `show_cpuinfo()`, and `page_is_ram()`.

It also defines lookup tables for system/variation names and the exported `cpuinfo_op` sequence operations used by `/proc/cpuinfo`.

## Control Flow
`setup_arch()` is the central flow. It maps the HWRPB from firmware, determines whether boot came from SRM or MILO, enables early SRM callbacks, copies and parses the command line, optionally enables SRM console output, and selects a machine vector either from `alpha_mv=` or from hardware type/variation lookup.

After vector selection it synchronizes HAE state, clears machine-check enable bits, discovers physical memory through `setup_memory()`, guesses cache sizes, invokes `alpha_mv.init_arch()` for platform setup, reserves standard IO resources, registers a default console, sets root-device defaults, validates ASN state, and finally invokes `setup_smp()` and `paging_init()`.

Separate initcalls register CPUs with the generic CPU subsystem and add a `pcspkr` platform device. Panic handling is wired through `alpha_panic_block`.

## Dependencies
The file depends on Alpha firmware structures in `hwrpb`, memblock, initrd helpers, SRM callback support, machine-vector definitions from many board files, generic console and CPU registration code, and platform-device support.

## Integration Points
This is the hub of Alpha architecture bring-up. It consumes machine-vector definitions from files such as `sys_alcor.c` and `sys_cabriolet.c`, calls `register_srm_console()` from `srmcons.c`, coordinates SMP via `smp.c`, and exposes architecture state used later by DMA, RTC, perf, and trap code.

## Risks
`setup_arch()` combines firmware interpretation, command-line policy, memory enumeration, and board selection, so mistakes are catastrophic and often fail before conventional debugging is available. The machine-vector lookup tables must remain synchronized with actual compiled board support. Cache probing code and HWRPB interpretation are also firmware-sensitive.

## Test/Build Signals
Strong signals include successful boot on diverse Alpha boards, correct machine-vector selection logs, valid `/proc/cpuinfo`, working memory sizing and initrd placement, and successful CPU registration via `arch_initcall(register_cpus)`. The `device_initcall(add_pcspkr)` path is another small integration signal.
