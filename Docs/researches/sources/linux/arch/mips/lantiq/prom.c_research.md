# Research: sources/linux/arch/mips/lantiq/prom.c

## Purpose
- Provides the common Lantiq PROM and early memory setup layer, including command-line extraction, FDT handoff, SoC descriptor ownership, and optional SMP secondary-CPU status fixups.

## Important APIs/Data Structures
- Global exported state includes `ebu_lock` and the shared SoC descriptor consumed through `get_system_type()` and `ltq_soc_type()`.
- `prom_init_cmdline()`, `plat_mem_setup()`, and `prom_init()` are the main initialization hooks.
- When `CONFIG_MIPS_MT_SMP` is enabled, `lantiq_init_secondary()` is installed into copied `vsmp_smp_ops` state.

## Control Flow
- `prom_init()` calls the SoC-specific `ltq_soc_detect()` implementation, formats the final system-type string, logs it, and reconstructs `arcs_cmdline` from firmware arguments.
- `plat_mem_setup()` establishes the I/O and memory resource ranges, sets the KSEG1 I/O base, fetches the device tree with `get_fdt()`, and passes it into `__dt_setup_arch()` so memory and chosen-node parsing occur.
- For SMP-capable builds, the code clones `vsmp_smp_ops`, overrides `init_secondary` to force interrupt-mask setup for secondary CPUs, and registers the customized ops.

## Dependencies
- Depends on common MIPS PROM, bootinfo, time, memblock, and OF-FDT services.
- Relies on SoC-specific `ltq_soc_detect()` implementations in either `xway/prom.c` or `falcon/prom.c`.

## Integration Points
- This file is the common front door from MIPS boot firmware into Lantiq-specific runtime initialization.
- The exported `ebu_lock` is a cross-driver synchronization primitive for EBU accesses after boot.

## Risks
- Failure to find a DTB or parse firmware arguments correctly leaves the platform without memory layout or board description information.
- SMP secondary-status handling is subtle; an incorrect override can leave secondary VPEs running with the wrong interrupt mask.

## Test/Build Signals
- Visible runtime signals are the `SoC:` log line and a successful transition into `__dt_setup_arch()` without a panic.
- Board boot, command-line propagation, and SMP secondary startup are the main functional tests.
