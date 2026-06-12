# Research: sources/linux/arch/arm/mach-hisi/Kconfig

## Purpose
- This Kconfig file defines the build-time entry points for HiSilicon ARM support under `mach-hisi`.
- It captures which SoC or machine symbols exist, what architecture constraints they depend on, and which generic ARM subsystems they pull in automatically.

## Important APIs/Data Structures
- Primary configuration symbols include `ARCH_HISI`, `ARCH_HI3`, `ARCH_HIP01`, `ARCH_HIP04`, `ARCH_HIX5HD2`.
- Important selected dependencies include `ARM_AMBA`, `ARM_GIC`, `ARM_TIMER_SP804`, `POWER_RESET`, `POWER_RESET_HISI`, `POWER_SUPPLY`.

## Control Flow
- There is no runtime control flow. Kconfig evaluates the dependency clauses first, then exposes or hides symbols and propagates `select` edges into the final `.config`.
- Downstream Makefiles and C sources key off the chosen symbols, so the control flow here is effectively a build-time gate for the machine directory.

## Dependencies
- This file depends on higher-level ARM architecture options and generic subsystem symbols referenced in its `depends on` and `select` clauses.
- It feeds directly into the matching `sources/linux/arch/arm/mach-hisi/Makefile` object selections and into `#ifdef CONFIG_*` branches in the surrounding sources.

## Integration Points
- Integration happens through Kbuild: once a symbol from this file is enabled, the machine directory's objects become eligible for compilation and registration.
- The file also integrates with menuconfig-style tooling by defining the user-visible prompts and help text for the platform family.

## Risks
- A seemingly small build-graph change here can silently add or remove entire machine features because the file controls object selection instead of runtime branching.
- Configuration drift is the main risk: machine support may still compile while dropping PM, SMP, IRQ, or DT helpers that other files assume are present.

## Test/Build Signals
- Kconfig visibility is the primary signal here: enabling `ARCH_HISI` exposes this directory's objects and selects its prerequisite subsystems.
- Breakage usually appears as unmet dependencies, missing selected infrastructure, or machine support disappearing from `make menuconfig`.
