# Research: sources/linux/arch/openrisc/include/asm/cpuinfo.h

## Purpose
This header provides OpenRISC CPU information structure declarations for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Key types or state carriers include `cache_desc`, `cpuinfo_or1k`.
- Important macros and constants include `__ASM_OPENRISC_CPUINFO_H`.
- The file is built around dependencies from `<asm/spr.h>`, `<asm/spr_defs.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm/spr.h>`, `<asm/spr_defs.h>`.
- Cross-file linkage is visible through declarations such as `setup_cpuinfo`, `cpu_cache_is_present`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__ASM_OPENRISC_CPUINFO_H` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
