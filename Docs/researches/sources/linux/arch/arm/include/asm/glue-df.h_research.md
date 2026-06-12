# Research: sources/linux/arch/arm/include/asm/glue-df.h

## Purpose
Selects the correct low-level implementation glue for ARM glue df based on the configured processor and memory-management model.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `ASM_GLUE_DF_H`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CPU_ABRT_EV4`, `CONFIG_CPU_ABRT_LV4T`, `CONFIG_CPU_ABRT_EV4T`, `CONFIG_CPU_ABRT_EV5T`, `CONFIG_CPU_ABRT_EV5TJ`, `CONFIG_CPU_ABRT_EV6`, and 2 more, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- The dominant decision point is preprocessor dispatch: the included implementation fragment depends on the selected CPU, cache, or fault-model configuration.

## Dependencies
- Direct includes are `asm/glue.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CPU_ABRT_EV4`, `CONFIG_CPU_ABRT_LV4T`, `CONFIG_CPU_ABRT_EV4T`, `CONFIG_CPU_ABRT_EV5T`, `CONFIG_CPU_ABRT_EV5TJ`, `CONFIG_CPU_ABRT_EV6`, and 2 more.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `ASM_GLUE_DF_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `#error`.
- There are 8 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
