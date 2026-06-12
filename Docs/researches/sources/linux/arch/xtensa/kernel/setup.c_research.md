# Research: sources/linux/arch/xtensa/kernel/setup.c

**Purpose**
Bootstraps the Xtensa architecture before generic init takes over. It parses boot tags and device-tree data, initializes MMU/KASAN state, reserves architecture-owned memory regions, wires platform hooks, and publishes `/proc/cpuinfo` data.

**Important APIs/Data Structures**
- Boot tag parsers: `parse_tag_mem`, `parse_tag_initrd`, `parse_tag_fdt`, `parse_tag_cmdline`.
- `init_arch()` for very early Xtensa bring-up and `setup_arch()` for later memory/platform setup.
- Restart and power control entry points: `cpu_reset()`, `machine_restart()`, `machine_halt()`, `machine_power_off()`.
- Per-CPU `cpu_data` and `cpuinfo_op` seq operations for `/proc/cpuinfo`.
- Exported symbol `xtensa_kio_paddr` used by MMU/IO mapping code.

**Control Flow**
Early boot starts in `init_arch()`: optional early trap setup, `init_mmu()`, `kasan_early_init()`, boot-param parsing, optional DT scanning, fallback command line selection, and `platform_init()`. Later `setup_arch()` records the command line, reserves initrd/text/vector/XIP/reset regions, runs early param parsing, bootmem/KASAN/device-tree materialization, optional SMP CPU discovery, then paging and zone initialization. CPU reset paths rebuild low-level MMU state and jump to the reset vector, while procfs callbacks format static CPU capability data.

**Dependencies**
- Linux boot/memblock/procfs/of infrastructure.
- Xtensa headers for boot params, MMU context, sections, SMP, traps, and platform callbacks.
- Depends on linker-defined section symbols for kernel text, vector sections, XIP images, and reset vectors.

**Integration Points**
- Feeds `mm/init.c`, `mm/mmu.c`, `mm/kasan_init.c`, and `kernel/traps.c` through ordered early-init calls.
- Calls `platform_setup()`/`platform_init()` so board files can extend the boot flow.
- Exposes `xtensa_kio_paddr` for `mm/mmu.c` IO-window reprogramming.

**Risks**
- Heavy reliance on linker symbols and config combinations means reserved-range bugs can corrupt boot memory silently.
- The reset path contains architecture-specific TLB reprogramming and identity-mapping logic that is easy to break on MMUv3/spanning-way variants.
- Parsing malformed boot tags or DT ranges can mis-size RAM or IO windows early enough that later failures are hard to attribute.

**Test/Build Signals**
- Build signal: compiled as Xtensa kernel bring-up code and gated by many config macros such as `CONFIG_USE_OF`, `CONFIG_SMP`, `CONFIG_XIP_KERNEL`, and `CONFIG_PROC_FS`.
- Runtime signal: prints config IDs and populates `/proc/cpuinfo`; boot failures in this file tend to appear before normal console/service startup.
