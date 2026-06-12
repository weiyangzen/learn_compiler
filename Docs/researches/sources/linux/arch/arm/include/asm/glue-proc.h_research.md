# Research: sources/linux/arch/arm/include/asm/glue-proc.h

## Purpose
Work out if we need multiple CPU support CPU_NAME - the prefix for CPU related functions

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `ASM_GLUE_PROC_H`, `cpu_proc_init`, `cpu_proc_fin`, `cpu_reset`, `cpu_do_idle`, `cpu_dcache_clean_area`, `cpu_do_switch_mm`, `cpu_set_pte_ext`, and 3 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CPU_ARM7TDMI`, `CONFIG_CPU_ARM720T`, `CONFIG_CPU_ARM740T`, `CONFIG_CPU_ARM9TDMI`, `CONFIG_CPU_ARM920T`, `CONFIG_CPU_ARM922T`, and 20 more, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- The dominant decision point is preprocessor dispatch: the included implementation fragment depends on the selected CPU, cache, or fault-model configuration.

## Dependencies
- Direct includes are `asm/glue.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CPU_ARM7TDMI`, `CONFIG_CPU_ARM720T`, `CONFIG_CPU_ARM740T`, `CONFIG_CPU_ARM9TDMI`, `CONFIG_CPU_ARM920T`, `CONFIG_CPU_ARM922T`, and 20 more.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `ASM_GLUE_PROC_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 26 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
