# Research: sources/linux/arch/sh/include/asm/perf_event.h

## Purpose
Defines the SH perf event register snapshot layout and PMU integration hooks.

## Important APIs/Data Structures
- Primary callable routines include `register_sh_pmu`, `reserve_pmc_hardware`, `release_pmc_hardware`.
- Key data structures or typed layouts include `struct sh_pmu`.
- Important macros and constants include `__ASM_SH_PERF_EVENT_H`, `MAX_HWEVENTS`.

## Control Flow
- The file's executable flow is concentrated in `register_sh_pmu`, `reserve_pmc_hardware`, `release_pmc_hardware`, which are the main entry points other SH code reaches.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Cross-file linkage is visible through extern declarations like `register_sh_pmu`, `reserve_pmc_hardware`, `release_pmc_hardware`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `register_sh_pmu`, `reserve_pmc_hardware`, `release_pmc_hardware`.
- File shape signal: this header is 30 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
