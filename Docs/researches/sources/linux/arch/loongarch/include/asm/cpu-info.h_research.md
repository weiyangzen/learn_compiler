# Research: sources/linux/arch/loongarch/include/asm/cpu-info.h

## Purpose
Defines the LoongArch-side contract for per-CPU identification and cache topology. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: CACHE_LEVEL_MAX, CACHE_LEAVES_MAX, boot_cpu_data, current_cpu_data, raw_current_cpu_data, cpu_family_string, cpu_full_name_string
- structs: cache_desc, cpuinfo_loongarch
- functions/hooks: cpus_are_siblings, cpu_asid_mask, set_cpu_asid_mask, cpu_probe

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as cpus_are_siblings, cpu_asid_mask, set_cpu_asid_mask, cpu_probe. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/cache.h>, <linux/types.h>, <asm/loongarch.h>
- externally provided symbols: cpu_probe

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
