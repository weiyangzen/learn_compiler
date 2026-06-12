# Research: sources/linux/tools/perf/tests/dwarf-unwind.c

## Purpose
This test validates DWARF user stack unwinding by constructing a known call chain and comparing resolved symbols in both caller and callee orders.

## Important APIs and Data Structures
`unwind_entry` compares each unwind frame against an expected `funcs` array. Global functions are deliberately exported to survive stripping. `global_unwind_retval` prevents repeated unwind work inside the bsearch comparator.

## Control flow
`test__dwarf_unwind` enables DWARF callchain mode, creates a live machine and thread, then calls a noinline chain ending in `bsearch`. The comparator triggers `test_dwarf_unwind__thread`, which captures an arch unwind sample and calls `unwind__get_entries` twice, once for caller order and once for callee order.

## Dependencies
It depends on perf unwind support, architecture implementation of `test__arch_unwind_sample`, symbol resolution, live machine/thread setup, libc `bsearch`, and compiler controls for tail-call avoidance.

## Integration points
Registered as `DEFINE_SUITE("Test dwarf unwind", dwarf_unwind)`. It uses global `callchain_param` and `dwarf_callchain_users`.

## Risks
Compiler optimization, missing unwind info, stripped symbols, or unresolved shared-object frames can break expected frame matching. Tail-call suppression uses attributes where available and memory barriers otherwise.

## Test and Build Signals
Runtime signal is `perf test "Test dwarf unwind"` resolving exactly `MAX_STACK` expected frames in both callchain orders.
