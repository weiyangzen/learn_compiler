# Research: sources/linux/arch/microblaze/kernel/cpu/cpuinfo.c

## Purpose
Owns the global `cpuinfo` object, the version/family lookup tables, and the early boot logic that chooses between static DTS parsing and PVR-assisted population.

## Important APIs/Data Structures
Defines `cpu_ver_lookup[]`, `family_string_lookup[]`, global `struct cpuinfo cpuinfo`, and `setup_cpuinfo()` / `setup_cpuinfo_clk()`. The `cpu` device node pointer is cached between the two setup phases.

## Control Flow
`setup_cpuinfo()` gets CPU node 0, logs initialization, then switches on `cpu_has_pvr()`. No-PVR and default cases use `set_cpuinfo_static()`. The “full PVR support” case first seeds from DTS and then overlays with `set_cpuinfo_pvr_full()`. It warns if privileged stream instructions are enabled and releases the OF node. `setup_cpuinfo_clk()` later acquires the CPU clock through common clock framework; if that fails it falls back to the `timebase-frequency` property and aborts with `BUG()` if the frequency stays zero.

## Dependencies
Depends on OF CPU-node lookup, common clock framework, `asm/cpuinfo.h`, and `asm/pvr.h`.

## Integration Points
Called during `setup_arch()` and `time_init()`. Its global `cpuinfo` is consumed throughout cache, timer, procfs, and debug code.

## Risks
The file trusts `cpu_has_pvr()` semantics; that helper’s comment and return handling are easy to misread. A missing CPU node or zero clock frequency is fatal to sane platform bring-up.

## Test/Build Signals
Boot logs distinguish the chosen CPU info path and show clock fallback failures. The shared lookup tables are used by `mb.c` for human-readable `/proc/cpuinfo` output.
