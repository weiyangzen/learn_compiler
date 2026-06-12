# Research: sources/linux/arch/openrisc/kernel/cacheinfo.c

## Purpose
Builds Linux cacheinfo descriptors from OpenRISC CPU cache metadata so sysfs and generic cache topology code can describe the processor caches correctly.

## Important APIs/Data Structures
- functions: `ci_leaf_init`, `init_cache_level`, `populate_cache_leaves`
- data structures/types: `struct cacheinfo`, `enum cache_type`, `struct cache_desc`, `struct cpuinfo_or1k`, `struct cpu_cacheinfo`

## Control Flow
Initialization code derives cache levels and leaf descriptors from CPU feature registers, fills Linux cacheinfo records, and exposes them to generic topology code.

## Dependencies
- Direct includes: `linux/cacheinfo.h`, `asm/cpuinfo.h`, `asm/spr.h`, `asm/spr_defs.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `ci_leaf_init`, `init_cache_level`, `populate_cache_leaves`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
