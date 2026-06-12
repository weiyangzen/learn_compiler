# Research: sources/linux/tools/testing/selftests/bpf/progs/arena_atomics.c

## Purpose
Exercises atomic operations on BPF arena globals and arena memory, including arithmetic, bitwise, exchange, compare-exchange, use-after-free recovery, and acquire/release instructions.

## Important APIs/Data Structures
Defines a mmapable `BPF_MAP_TYPE_ARENA`, many `__arena_global` input/result variables, `skip_all_tests`, `skip_lacq_srel_tests`, and `pid`. Uses GCC `__sync_*`, C11 `__c11_atomic_fetch_*` when available, `bpf_arena_alloc_pages`, `bpf_arena_free_pages`, inline BPF atomic instruction encoding, and raw tracepoint/syscall sections.

## Control Flow
Raw tracepoint programs check `pid`, perform one atomic operation family, and write result globals. The syscall `uaf` allocates then frees an arena page and deliberately attempts atomic operations to test recovery on unsupported architectures. Acquire/release programs emit inline instructions when the target supports address-space casts and required architecture features.

## Dependencies
Depends on `bpf_arena_common.h`, kernel filter instruction macros, `bpf_misc.h`, target-architecture feature macros, clang version behavior, and `ENABLE_ATOMICS_TESTS`.

## Integration Points
Integrates arena map address-space support with BPF atomics code generation and verifier/runtime selftests.

## Risks
Highly target and compiler dependent. Skip globals intentionally disable tests when atomics, address-space casts, or memory-ordering features are unavailable. Inline instruction encodings are fragile if opcode definitions change.

## Test/Build Signals
Success is signaled by skeleton load, skip flags set appropriately, tracepoint execution for the current PID, and userspace-observed result globals matching expected atomic old/new values and acquire/release stores.
