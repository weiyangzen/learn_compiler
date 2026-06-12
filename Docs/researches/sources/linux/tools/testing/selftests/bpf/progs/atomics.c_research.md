# Research: sources/linux/tools/testing/selftests/bpf/progs/atomics.c

## Purpose
Exercises standard BPF atomic operations on global and stack variables for add, subtract, bitwise and/or/xor, compare-exchange, and exchange.

## Important APIs/Data Structures
Defines `skip_tests`, `pid`, value/result globals for each operation family, raw tracepoint programs, and uses GCC atomic builtins `__sync_fetch_and_add`, `__sync_fetch_and_sub`, `__sync_fetch_and_and`, `__sync_fetch_and_or`, `__sync_fetch_and_xor`, `__sync_val_compare_and_swap`, and `__sync_lock_test_and_set`.

## Control Flow
Each raw tracepoint program filters by current PID, performs its operation family when `ENABLE_ATOMICS_TESTS` is set, and stores old values/results into globals for userspace validation.

## Dependencies
Depends on `linux/bpf.h`, BPF helper/tracing headers, `stdbool.h`, and compile-time atomics support.

## Integration Points
Integrates compiler-emitted BPF atomics with raw tracepoint execution and skeleton BSS/data validation.

## Risks
Unsupported targets set `skip_tests`. Atomic codegen or verifier acceptance can vary by architecture and compiler features.

## Test/Build Signals
Success is tracepoint execution for the configured PID and result globals reflecting expected atomic old values and final values for each operation family.
