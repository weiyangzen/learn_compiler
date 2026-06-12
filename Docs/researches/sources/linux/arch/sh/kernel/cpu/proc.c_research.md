# Research: sources/linux/arch/sh/kernel/cpu/proc.c

## Purpose
Formats SH CPU, cache, and feature information for `/proc/cpuinfo`.

## Important APIs/Data Structures
- Function `show_cpuflags()`.
- Function `show_cacheinfo()`.
- Function `show_cpuinfo()`.
- Function `c_stop()`.
- Export `EXPORT_SYMBOL(get_cpu_subtype);`.
- Key local object `struct cache_info info)`.
- Key local object `struct sh_cpuinfo *c = v;`.

## Control Flow
The seq-file iterator walks online CPUs, formats family/type/cut/cache information, translates feature bits into symbolic names, and emits one `/proc/cpuinfo` stanza per present processor.

## Dependencies
- Includes <linux/seq_file.h>
- Includes <linux/kernel.h>
- Includes <linux/module.h>
- Includes <asm/machvec.h>
- Includes <asm/processor.h>
- Exports symbols to other SH architecture objects or drivers.

## Integration Points
- Publishes `EXPORT_SYMBOL(get_cpu_subtype);` to other translation units.
- Backs the SH `/proc/cpuinfo` seq-operations table.

## Risks
Most risk is stale reporting: if feature flags or cache geometry are wrong, userspace sees misleading CPU capability data and may choose bad code paths.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Consumers linking against the exported symbol are an additional build-time guardrail.
- Readable, sane `/proc/cpuinfo` output validates the reporting path.
