# Research: sources/linux/arch/powerpc/kernel/setup_64.c

## Purpose
This is the 64-bit PowerPC early setup implementation. It handles pre-MMU boot sequencing, PACA installation, exception/endian configuration, secondary-CPU release, cache metadata discovery, bolted/emergency stack allocation, per-CPU area setup, and several platform policy decisions.

## Important APIs/Data Structures
- `early_setup(unsigned long dt_ptr)` and `early_setup_secondary()`: primary and secondary early boot entry points.
- `struct ppc64_caches ppc64_caches`: architecture-wide cache metadata used by flushing and user ABI reporting.
- `setup_tlb_core_data()`, `check_smt_enabled()`, `smp_release_cpus()`, `initialize_cache_info()`, `irqstack_early_init()`, `exc_lvl_early_init()`, `emergency_stack_init()`, and `setup_per_cpu_areas()`.
- `ppc64_bolted_size()`: computes the linear-mapping range safe from translation faults.
- `spr_default_dscr`: boot-time default DSCR snapshot from firmware.

## Control Flow
- `early_setup()` installs a temporary PACA, performs CPU feature discovery, parses the early device tree, allocates the real PACA for the boot CPU, configures exceptions and KUP, applies feature fixups, initializes the MMU and early ioremap, records default SPR values, and finally marks the CPU ready for interrupt delivery.
- `configure_exceptions()` selects pseries vs native exception/endian handling and may disable user-visible SCV support when PR KVM constraints apply.
- `smp_release_cpus()` releases secondaries from the firmware/common spin loop when that boot method is in use.
- `initialize_cache_info()` parses CPU/cache device-tree nodes, with POWER8-specific hard-coded fallbacks.
- Stack helpers allocate bolted interrupt stacks and low-address emergency stacks; `setup_per_cpu_areas()` then builds the percpu allocator and writes offsets into each PACA.

## Dependencies
- PACA, MMU, DT CPU feature, firmware, OPAL/pseries, memblock, text patching, KUP, and ftrace infrastructure.
- `setup-common.c` for the later `setup_arch()` sequence that calls many of these helpers.
- Security code depends on cache metadata and bolted-size calculations defined here.

## Integration Points
- Head/boot assembly enters `early_setup()` before generic kernel startup.
- Interrupt and exception assembly later consumes the PACA pointers and emergency stack fields populated here.
- `security.c` uses `ppc64_caches` and `ppc64_bolted_size()` when building fallback L1D flush state.

## Risks
- The code is highly order-sensitive because it runs while translation, PACA state, and exception handling are only partially initialized.
- Several paths depend on firmware mode, endian mode, MMU mode, and guest/hypervisor state.
- Emergency machine-check handling on LPARs requires below-4-GB addressability, which constrains stack placement.

## Test/Build Signals
- Includes `early_initcall(disable_hardlockup_detector)`.
- Many branches are gated by `CONFIG_SMP`, `CONFIG_PPC_BOOK3E_64`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_MEMORY_HOTPLUG`, and firmware feature checks.
- There are no self-tests; successful early boot and stable interrupt/secondary CPU bring-up are the practical validation signals.
