# Research: sources/linux/tools/testing/selftests/bpf/progs/mptcp_sockmap.c
## Purpose
This file is a focused Linux BPF selftest source for MPTCP sockmap and sk_skb stream verdict behavior. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"bpf_tracing_net.h"`.
- Local/declared structs: `bpf_sock`.
- BPF maps:
- `sock_map (BPF_MAP_TYPE_SOCKMAP)`
- Globals/data symbols: `_license`, `sk_index`, `redirect_idx`, `trace_port`, `helper_ret`, `mptcp_sockmap_inject`, `mptcp_sockmap_redirect`.
- BPF helper/kfunc calls observed: `bpf_sock_map_update`, `bpf_sk_redirect_map`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `sockops`, `sk_skb/stream_verdict`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `mptcp_sockmap_inject [SEC("sockops")]`
- `mptcp_sockmap_redirect [SEC("sk_skb/stream_verdict")]`

## Dependencies
- Depends on BPF tracing program macros, network tracing type shims.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 43 lines.
- SEC sections: `license`, `.maps`, `sockops`, `sk_skb/stream_verdict`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
