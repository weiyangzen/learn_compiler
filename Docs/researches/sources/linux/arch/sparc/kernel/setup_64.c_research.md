# Research: sources/linux/arch/sparc/kernel/setup_64.c

## Purpose
This file performs SPARC64 early architecture setup. It parses boot arguments, registers the PROM early console, applies runtime instruction patching for CPU family and hypervisor features, initializes early CPU and timing state, derives ELF hardware capability bits, allocates per-CPU IRQ stacks, and exposes a few machine-control hooks.

## Important APIs/Data Structures
- Early entrypoints: `start_early_boot()`, `setup_arch()`.
- Boot parsing: `process_switch()`, `boot_flags_init()`, `cmdline_memory_size`, `reboot_command`.
- Runtime patching helpers: `per_cpu_patch()`, `sun4v_patch_1insn_range()`, `sun4v_patch_2insn_range()`, `sun_m7_patch_2insn_range()`, `sun4v_patch()`, `popc_patch()`, `pause_patch()`.
- Capability reporting: `sparc64_elf_hwcap`, `cpucap_info()`, `init_sparc64_elf_hwcap()`.
- Resource setup: `alloc_irqstack_bootmem()`.

## Control Flow
`start_early_boot()` is the very early path: it detects Starfire, applies per-CPU and sun4v patches, initializes CPU poke logic, validates the boot CPU ID, records it in thread info, initializes early timekeeping, reports PROM init status, and enters `start_kernel()`. `setup_arch()` later reads boot args, parses early params, optionally registers the PROM console, logs `SUN4U` or `SUN4V`, initializes IDPROM and root-device state, optionally imports network boot parameters from `/chosen`, initializes the boot CPU trap block, sets up paging, derives and reports ELF hwcaps, and allocates hardirq/softirq stacks for all possible CPUs. The hwcap code combines baseline V8/V9 features, TLB-type and sun4v chip-type knowledge, and machine-description `hwcap-list` contents, then applies instruction patching when `POPC` or `PAUSE` support is available.

## Dependencies
- PROM, MMU, timer, and CPU-topology infrastructure.
- Machine description access via `mdesc`.
- Linker-defined patch sections consumed by the patch helpers.
- Optional networking boot configuration under `CONFIG_IP_PNP`.

## Integration Points
This file drives several other low-level files. The patch helpers modify instructions in assembly files such as `rtrap_64.S`. CPU capabilities here affect userspace ABI exposure through ELF hwcap bits. The allocated IRQ stacks are consumed by interrupt-entry code, and the Stop-A hook exposed here is controlled through the sysctl defined in `setup.c`.

## Risks
The code combines early boot sequencing, self-modifying code, feature discovery, and ABI-visible hwcap computation. A mismatch between patch sections and expected instructions can break trap handling or hypervisor entry. Incorrect hwcap derivation can expose instructions userspace cannot safely execute. Early stack allocation and trap-block initialization failures are fatal.

## Test/Build Signals
Build signals include many linker patch sections and exported symbols such as `sparc64_elf_hwcap` and `stop_a_enabled`. Runtime signals are architecture logs (`ARCH: SUN4V`/`SUN4U`), `CPU CAPS:` output, correct `/proc/cpuinfo` capability exposure, and successful interrupt handling using allocated per-CPU IRQ stacks.
