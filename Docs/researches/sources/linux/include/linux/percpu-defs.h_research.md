# Research: sources/linux/include/linux/percpu-defs.h

## Purpose
Provides the foundational macros for declaring, defining, exporting, locating, and operating on per-CPU variables. It is intended for per-CPU implementation and architecture headers, not direct general inclusion.

## Important APIs/Data Structures
Declaration macros include `DECLARE_PER_CPU_SECTION`, `DEFINE_PER_CPU_SECTION`, `DECLARE_PER_CPU`, `DEFINE_PER_CPU`, cache-hot/shared-aligned/page-aligned/read-mostly variants, and decrypted variants. Access macros include `per_cpu_ptr()`, `raw_cpu_ptr()`, `this_cpu_ptr()`, `per_cpu()`, `get_cpu_var()`, `put_cpu_var()`, `get_cpu_ptr()`, and `put_cpu_ptr()`. Operation families include raw, `__this_cpu_*`, and `this_cpu_*` read/write/add/and/or/xchg/cmpxchg helpers selected by scalar size.

## Control Flow
Macros verify the per-CPU address space, compute CPU offsets on SMP, and dispatch size-specific arch operations for 1-, 2-, 4-, and 8-byte scalars. `get_cpu_*` disables preemption before returning a current-CPU pointer and `put_cpu_*` reenables it. `__this_cpu_*` variants assert preemption safety, while `this_cpu_*` variants provide implied protection.

## Dependencies
The file assumes architecture-provided `asm/percpu.h`, section names, `per_cpu_offset()`, `my_cpu_offset`, preemption APIs, compiler attributes, sparse address-space annotations, and optional debug-preempt hooks.

## Integration Points
All higher-level per-CPU facilities, including counters, refcounts, rwsems, perf per-CPU state, and CPU-local allocators, rely on these declarations and accessors.

## Risks
Using raw operations without preemption/interrupt protection can corrupt CPU-local data after migration or interrupt reentry. Declaration and definition section mismatches cause linkage or addressing bugs. Weak per-CPU definitions impose uniqueness and scope restrictions on affected architectures.

## Test/Build Signals
Compile-time coverage catches unsupported scalar sizes through `__bad_size_call_parameter()`. SMP, UP, debug-preempt, module, and architecture-specific builds are necessary to validate all macro branches.
