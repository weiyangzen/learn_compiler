# Research: sources/linux/samples/bpf/hbm_kern.h

## Purpose
Provides common includes, maps, constants, and helper routines for HBM BPF programs.

## Important APIs/Data Structures
Defines return bits `DROP_PKT`, `ALLOW_PKT`, `CWR`; thresholds for credit/time congestion; conversion macros `CREDIT_PER_NS`, `BYTES_PER_NS`, `BYTES_TO_NS`; maps `queue_state` and `queue_stats`; `struct hbm_pkt_info`; helpers `get_tcp_info`, `hbm_get_pkt_info`, `hbm_init_vqueue`, `hbm_init_edt_vqueue`, and `hbm_update_stats`.

## Control Flow
Packet helpers inspect IPv4/IPv6 headers and TCP socket state. Queue initialization sets credit or EDT timestamp state. `hbm_update_stats` atomically accumulates counters when enabled and records return-value categories.

## Dependencies
Depends on Linux networking UAPI headers, BPF helpers, `bpf_endian`, `hbm.h`, cgroup storage maps, socket and TCP helper availability, and `bpf_spin_lock` support.

## Integration Points
Included by `hbm_out_kern.c` and `hbm_edt_kern.c`. It is the shared BPF-side ABI and policy support layer for the HBM sample.

## Risks
Header parsing only reads enough bytes for version/protocol and treats IPv6 traffic class through `flow_lbl[0]`. Stats use atomic increments on shared map fields, and threshold constants encode one policy profile. Disabling debug rewrites `bpf_printk` to nothing.

## Test/Build Signals
Successful compilation of both HBM BPF variants confirms helper availability. Runtime stats in `hbm.<id>.out` validate `hbm_update_stats` and map layout.
