# Research: sources/linux/arch/mips/loongson64/cpucfg-emul.c

## Purpose
- Synthesizes Loongson CPUCFG feature words for older processors that lack native CPUCFG instructions.

## Important APIs/Data Structures
- `loongson3_cpucfg_synthesize_data()` fills `cpuinfo_mips.loongson3_cpucfg_data[0..2]` based on processor ID, optional config register probing, and ASE/option bits.
- Helper routines such as `probe_uca()`, `decode_loongson_config6()`, and `patch_cpucfg_sel{1,2,3}()` merge dynamic features into the synthetic words.

## Control Flow
- The function first filters to Loongson CPUs, bails out if native CPUCFG exists, seeds feature words by exact revision matches, patches in runtime-detected features, then exposes `HWCAP_LOONGSON_CPUCFG` to userspace.

## Dependencies
- Relies on CP0 register reads, processor ID constants, `cpuinfo_mips` feature fields, and Loongson-specific register bit definitions.

## Integration Points
- Bridges older Loongson hardware to newer software expectations that query CPUCFG or user-visible HWCAP state.

## Risks
- Revision tables are explicit and conservative; missing a CPU revision means silent under-reporting of capabilities, while over-reporting would break userspace assumptions.

## Test/Build Signals
- Enable `CONFIG_CPU_LOONGSON3_CPUCFG_EMULATION` and verify that affected CPUs expose consistent CPUCFG-derived features and `HWCAP_LOONGSON_CPUCFG`.
