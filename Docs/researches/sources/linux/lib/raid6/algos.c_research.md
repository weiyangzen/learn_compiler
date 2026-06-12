# Research: sources/linux/lib/raid6/algos.c

## Purpose

Maintains RAID6 syndrome/recovery algorithm lists, selects the active implementations, and exports selected function pointers.

## Important APIs and Data Structures

- Defines global `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Lists `raid6_algos[]` and `raid6_recov_algos[]` by architecture and priority.
- Implements `raid6_choose_gen()`, `raid6_choose_recov()`, and `raid6_select_algo()`.

## Control Flow

- `raid6_select_algo()` allocates test pages, fills data from `raid6_gfmul`, chooses a syndrome generator by priority or benchmark, chooses the highest-priority valid recovery backend, frees pages, and returns status.
- Benchmark mode times `gen_syndrome()` and optional `xor_syndrome()` under preemption disable; non-benchmark mode selects the first valid highest-priority candidate.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on allocation, jiffies, preemption, module exports, and user-space test shims when not in kernel.

## Integration Points

- Called at `subsys_initcall` so md/RAID6 consumers see initialized function pointers.
- All architecture-specific RAID6 files integrate by defining entries referenced in the arrays.

## Risks

- A missing valid algorithm leaves exported function pointers unset and returns `-EINVAL`.
- Priority ordering matters when benchmarking is disabled.
- Benchmark timing during init must not overrun boot constraints.

## Test and Build Signals

- Build signal is linkage of all referenced algorithm symbols for enabled configs.
- Runtime signal is boot logs selecting both generation and recovery algorithms without `Yikes` errors.
