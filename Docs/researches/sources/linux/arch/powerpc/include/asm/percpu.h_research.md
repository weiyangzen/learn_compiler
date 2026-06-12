# Research: sources/linux/arch/powerpc/include/asm/percpu.h

## Purpose
Customizes generic percpu support for PowerPC, mainly by sourcing the current CPU offset from the PACA on PPC64 and exposing whether the first percpu chunk is paged.

## Important APIs/data structures
- `__my_cpu_offset` maps to `local_paca->data_offset` on PPC64 SMP.
- `__percpu_first_chunk_is_paged` static key and `percpu_first_chunk_is_paged` expose first-chunk layout state when needed.

## Control flow
Most logic is compile-time gating. When enabled, percpu accessors read the offset from the PACA, and callers can query the static-key-backed first-chunk paging mode.

## Dependencies
Includes jump labels, `asm-generic/percpu.h`, and `asm/paca.h`.

## Integration points
Used by generic percpu macros and low-level PowerPC SMP code that needs a fast current-CPU offset.

## Risks
Incorrect PACA offset wiring breaks all percpu accesses on PPC64 SMP. Static-key state also must stay aligned with actual allocator setup.

## Test/build signals
Signals include PPC64 SMP builds, percpu allocation/lookup coverage, and any paths that toggle or query first-chunk paging.
