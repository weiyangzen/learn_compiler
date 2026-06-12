# Research: sources/linux/tools/perf/util/bpf_skel/bperf_follower.bpf.c

## Purpose
Per-session bperf follower program that attaches to the shared leader and accumulates counter deltas for a selected global, CPU, PID, or TGID scope.

## Important APIs/data structures
- `diff_readings` is reused from the leader; `accum_readings` is per follower.
- `filter` maps CPU/PID/TGID keys to `bperf_filter_value` with an accumulation slot and exit marker.
- Globals `type`, `enabled`, and `inherit` are configured by userspace.
- Programs are fexit `fexit_XXX`, `on_newtask`, and `on_exittask`.

## Control flow
The fexit program runs after leader `on_switch`, checks filter type, finds the accumulation key, deletes exited filters when needed, and adds leader diff values to the appropriate per-CPU accumulation entry. Task lifecycle programs propagate filters to children when inheritance is enabled and mark exiting tasks.

## Dependencies
Requires the leader program's `diff_readings` map fd reused by userspace and attach target set to the leader's `on_switch`.

## Integration points
`bpf_counter.c` loads this skeleton per perf stat session, populates `filter`, attaches fexit/lifecycle programs, and reads `accum_readings`.

## Risks
Correct target filtering depends on PID/TGID and inheritance semantics. Fexit attachment capacity is limited by kernel trampoline limits. Missed task lifecycle events can leak or lose filter entries.

## Test/build signals
Runtime signals include fexit attach/load failures and mismatched totals when comparing global, CPU, PID, and inherited TGID counts against non-BPF perf stat.
