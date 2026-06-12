# Research: sources/linux/Makefile

## Purpose
Master Linux kernel build orchestrator that defines high-level targets, configuration synchronization, generated headers, modules, tests, Rust tooling, and cleanup flows.

## Important APIs/Data Structures
- targets/rules: __all, __sub-make, $(MAKECMDGOALS), __build_one_by_one, scripts_basic, $(objtree)/Makefile, outputmakefile, config, %config, all, $(KCONFIG_CONFIG), $(objtree)/include/config/auto.conf, vmlinux.a, vmlinux_o, vmlinux, include/config/kernel.release
- key variables: VERSION, PATCHLEVEL, SUBLEVEL, EXTRAVERSION, NAME, PHONY, this-makefile, abs_srctree, abs_output, MAKEFLAGS, LC_COLLATE, LC_NUMERIC, quiet, Q, KBUILD_EXTMOD, no-print-directory

## Control Flow
GNU make evaluates variable assignments first, then activates the relevant targets depending on the requested goal. The interesting flow here is the dependency graph between generated artifacts, phony preparation targets, and recursive descents into subdirectories.

## Dependencies
- system/library features touched directly: objcopy, strip, nm, xz, gzip

## Integration Points
- The rules participate in a larger recursive make graph; the target names listed here are entry points or intermediates, not self-contained standalone scripts.

## Risks
- Memory-mapping and coredump paths are environment-dependent; filesystem policy, coredump configuration, or address-space layout changes can skip or distort the intended scenario.
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the declared targets generate expected artifacts and whether recursive make goals succeed without stale or missing intermediates.
