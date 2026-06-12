# Research: sources/linux/arch/arm/include/asm/glue-cache.h

## Purpose
Cache Model

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `ASM_GLUE_CACHE_H`, `__cpuc_flush_icache_all`, `__cpuc_flush_kern_all`, `__cpuc_flush_kern_louis`, `__cpuc_flush_user_all`, `__cpuc_flush_user_range`, `__cpuc_coherent_kern_range`, `__cpuc_coherent_user_range`, and 2 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CPU_CACHE_V4`, `CONFIG_CPU_ARM920T`, `CONFIG_CPU_ARM922T`, `CONFIG_CPU_ARM925T`, `CONFIG_CPU_ARM1020`, `CONFIG_CPU_ARM1026`, and 16 more, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- The dominant decision point is preprocessor dispatch: the included implementation fragment depends on the selected CPU, cache, or fault-model configuration.

## Dependencies
- Direct includes are `asm/glue.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CPU_CACHE_V4`, `CONFIG_CPU_ARM920T`, `CONFIG_CPU_ARM922T`, `CONFIG_CPU_ARM925T`, `CONFIG_CPU_ARM1020`, `CONFIG_CPU_ARM1026`, and 16 more.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `ASM_GLUE_CACHE_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `#error`.
- There are 22 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
