# Research: sources/linux/samples/bpf/hbm.h

## Purpose
Defines shared Host Bandwidth Manager data structures used by userspace and BPF programs.

## Important APIs/Data Structures
`struct hbm_vqueue` holds a BPF spin lock, last timestamp, byte credit, and scaled rate. `struct hbm_queue_stats` holds configured rate, bitfield flags, packet/byte counters, timestamps, ECN/CWR/drop return counters, cwnd/rtt sums, and accumulated credit.

## Control Flow
No control flow; the structures are shared ABI between the loader and BPF maps.

## Dependencies
Requires `struct bpf_spin_lock` in BPF compilation contexts and compatible C layout on userspace and kernel-BPF sides.

## Integration Points
Included by `hbm.c` and `hbm_kern.h`; values appear in `queue_state` cgroup storage and `queue_stats` array maps.

## Risks
Layout changes break map value ABI between userspace and BPF. Bitfield layout for flags is compiler/ABI-sensitive, though both sides are compiled in the same sample environment.

## Test/Build Signals
Build success for both userspace and BPF HBM objects confirms type visibility. Runtime map updates of `queue_stats` validate layout compatibility.
