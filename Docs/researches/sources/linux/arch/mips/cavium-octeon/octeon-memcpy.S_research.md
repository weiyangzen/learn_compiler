# Research: sources/linux/arch/mips/cavium-octeon/octeon-memcpy.S

## Purpose
- Provides Octeon-tuned assembly implementations of `memcpy`, `memmove`, `__raw_copy_from_user`, `__raw_copy_to_user`, and the reverse-copy helper `__rmemcpy`.
- Combines high-throughput aligned copies with exception-aware user-copy semantics so faults return residual byte counts instead of crashing the kernel.

## Important APIs and Data Structures
- Exported entry points are `memcpy`, `memmove`, `__raw_copy_from_user`, and `__raw_copy_to_user`.
- The `EXC(...)` macro emits copy instructions plus exception table entries, tying load/store faults to recovery labels such as `l_exc`, `l_exc_copy`, and `s_exc_pNu`.
- The implementation uses calling-convention registers `a0/a1/a2` as `dst/src/len`, with `v0` preserving the `memcpy`/`memmove` return value.
- Endianness-sensitive macros (`LDFIRST`, `LDREST`, `STFIRST`, `STREST`) abstract unaligned word assembly.

## Control Flow
- `memcpy` enters `__memcpy`, returns `dst` in `v0`, then selects a fast path based on source alignment and remaining length.
- Large aligned copies prefetch source lines, move data in 16-word chunks, then fall back through 8-word, 4-word, word-sized, and byte-sized cleanup stages.
- Unaligned-source copies reconstruct words with paired partial-load instructions before converging on the same byte cleanup logic.
- Fault handlers distinguish load faults from store faults: load faults continue byte-by-byte to overwrite the remainder safely, while store faults return early with an adjusted residual count in `len`.
- `memmove` checks overlap and either tail-calls forward `__memcpy` or falls through to `__rmemcpy`, which copies backward byte-by-byte.

## Dependencies
- Depends on MIPS assembly support headers (`asm.h`, `asm-offsets.h`, `regdef.h`) and Linux exception-table handling.
- User-copy recovery assumes thread metadata such as `THREAD_BUADDR` and `TI_TASK` are compatible with the surrounding MIPS uaccess implementation.

## Integration Points
- Replaces generic C or less-specialized assembly copy routines for this Octeon target.
- User access paths depend on the nonstandard residual-byte convention expected by MIPS `copy_to_user`/`copy_from_user` wrappers.
- L2 cache locking code in `setup.c` explicitly references `memcpy`, showing that the platform treats this implementation as performance-critical boot code.

## Risks
- The file assumes Octeon hardware handles unaligned destinations efficiently; on mismatched cores this optimization would be incorrect.
- Exception recovery correctness depends on strict invariants around `AT`, `src`, `dst`, and partially copied ranges; small edits can break security-sensitive user-copy behavior.
- `memmove` uses a simple byte reverse-copy path rather than the aggressive block logic, so overlap-heavy workloads may be correct but slower.

## Test/Build Signals
- Exported symbols make this implementation a core ABI surface for the architecture.
- Presence of explicit exception table entries and user-copy backends signals that testing should include page-faulting copy paths, overlap cases for `memmove`, and alignment stress.
- There are no local compile-time conditionals beyond endianness/ABI assumptions, so assembly validation largely depends on successful architecture builds and runtime fault-injection coverage.
