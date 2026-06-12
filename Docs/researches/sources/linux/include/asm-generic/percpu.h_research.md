# Research: sources/linux/include/asm-generic/percpu.h

## Purpose
Defines the generic per-CPU addressing and operation layer, including raw, this_cpu, and cmpxchg-style fallbacks.

## Important APIs/Data Structures
- Macros and aliases: `_ASM_GENERIC_PERCPU_H_`, `__percpu_qual`, `per_cpu_offset(x)`, `__my_cpu_offset`, `my_cpu_offset`, `my_cpu_offset`, `arch_raw_cpu_ptr(ptr)`, `PER_CPU_BASE_SECTION`, `PER_CPU_BASE_SECTION`, `PER_CPU_ATTRIBUTES`, `raw_cpu_generic_read(pcp)`, `raw_cpu_generic_to_op(pcp, val, op)`, `raw_cpu_generic_add_return(pcp, val)`, `raw_cpu_generic_xchg(pcp, nval)`, `__cpu_fallback_try_cmpxchg(pcp, ovalp, nval, _cmpxchg)`, `raw_cpu_generic_try_cmpxchg(pcp, ovalp, nval)`, `raw_cpu_generic_cmpxchg(pcp, oval, nval)`, `__this_cpu_generic_read_nopreempt(pcp)`, and 99 more.
- Data declarations: 2 extern declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_DEBUG_PREEMPT`, `CONFIG_HAVE_SETUP_PER_CPU_AREA`, `CONFIG_SMP`. Architecture-provided symbols can short-circuit defaults through guards such as `PER_CPU_ATTRIBUTES`, `PER_CPU_BASE_SECTION`, `arch_raw_cpu_ptr`, `raw_cpu_add_1`, `raw_cpu_add_2`, `raw_cpu_add_4`, `raw_cpu_add_8`, `raw_cpu_add_return_1`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/compiler.h>`, `<linux/threads.h>`, `<linux/percpu-defs.h>`.
- Configuration symbols: `CONFIG_DEBUG_PREEMPT`, `CONFIG_HAVE_SETUP_PER_CPU_AREA`, `CONFIG_SMP`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_DEBUG_PREEMPT`, `CONFIG_HAVE_SETUP_PER_CPU_AREA`, `CONFIG_SMP`.
