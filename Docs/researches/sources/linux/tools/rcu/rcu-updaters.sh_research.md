# Research: sources/linux/tools/rcu/rcu-updaters.sh

## Purpose
This shell wrapper runs a bpftrace one-liner to count which RCU update primitives initiate or wait for grace periods. It can sample until interrupted or for a caller-specified duration.

## Important APIs/Data Structures
The script builds an optional `interval:s:DURATION { exit(); }` clause and passes a fixed list of `kprobe:` probes to `bpftrace`. The bpftrace map `@counts[func] = count()` aggregates hit counts by probed function name.

## Control Flow
If a duration argument is present, the script appends an interval exit clause. Otherwise it tells the user to press Control-C. It then invokes `bpftrace -e` with probes for `call_rcu`, SRCU, tasks RCU, barrier, synchronize, poll, conditional synchronize, and `rcu_gp_init`.

## Dependencies
It requires bpftrace, kernel kprobes, BPF tracing support, and sufficient privileges. The probed symbols must exist in the running kernel for counts to appear.

## Integration Points
It integrates with live kernel tracing and is useful for RCU workload characterization. The count for `rcu_gp_init()` represents normal non-expedited grace period starts, while other counts identify callers requesting updates or synchronization.

## Risks
Not all kernel builds export all probed function names, so bpftrace may print diagnostics for missing probes. Kprobes can perturb timing. The script does not validate that the duration is numeric.

## Test/Build Signals
There is no build step. A successful run ends with bpftrace printing the `@counts` histogram. Missing-symbol warnings are expected on some kernels and are not necessarily fatal.
