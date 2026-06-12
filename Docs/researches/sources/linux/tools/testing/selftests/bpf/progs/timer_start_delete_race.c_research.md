# Research: sources/linux/tools/testing/selftests/bpf/progs/timer_start_delete_race.c

## Purpose
This selftest stresses races between starting a BPF timer and deleting the map element that owns it. It targets value lifetime and timer cancellation safety under repeated helper calls.

## Important APIs and Data Structures
`struct map_value` contains a `struct bpf_timer`. `timer_map` is a hash map keyed by `int`, and `ITER_CNT` controls repeated operations. The global `cb_cnt` counts callback executions. Helpers include `bpf_map_lookup_elem`, `bpf_map_delete_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, and `bpf_timer_start`.

## Control Flow
The `start_timer` syscall program repeatedly looks up or initializes the timer value and starts the timer. The `delete_elem` syscall program repeatedly deletes the same key. The timer callback increments `cb_cnt`, allowing the harness to observe whether callbacks ran during the race.

## Dependencies
The program depends on BPF timers in hash-map values and syscall-program selftest execution.

## Integration Points
Userspace can run `start_timer` and `delete_elem` concurrently or in tight sequence to exercise races. The hash map key and `cb_cnt` global are the observable contract.

## Risks
Race tests can be timing-sensitive. A kernel bug may present as a crash, hang, or inconsistent callback count rather than a deterministic return code.

## Test/Build Signals
The expected signal is successful completion under stress without verifier rejection, kernel warning, or crash.
