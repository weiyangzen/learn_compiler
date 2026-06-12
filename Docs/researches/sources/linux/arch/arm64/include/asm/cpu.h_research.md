# Research: sources/linux/arch/arm64/include/asm/cpu.h

## Purpose
Defines the per-CPU architectural identification records that arm64 fills from feature and ID registers.

## Important APIs/Data Structures
- Structs: `cpuinfo_32bit`, `cpuinfo_arm64`, `kobject`.
- Functions and entry points: `cpuinfo_store_cpu`, `cpuinfo_store_boot_cpu`, `init_cpu_features`, `update_cpu_features`.
- Important macros/constants: `__ASM_CPU_H`.

## Control Flow
The header itself declares storage and update routines. The actual flow is: capture boot CPU registers, initialize feature state, and later compare or merge per-CPU information against the boot baseline.

## Dependencies
- Direct header dependencies: `<linux/cpu.h>`, `<linux/init.h>`, `<linux/percpu.h>`.

## Integration Points
Feeds cpufeature sanitization, sysfs CPU identity exposure, errata matching, and architecture capability decisions.

## Risks
If fields are omitted or updated inconsistently, later capability logic can reason from incomplete CPU identity data.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
