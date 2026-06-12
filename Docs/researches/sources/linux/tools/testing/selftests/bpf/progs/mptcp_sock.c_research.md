# Research: sources/linux/tools/testing/selftests/bpf/progs/mptcp_sock.c
## Purpose
This file is a focused Linux BPF selftest source for MPTCP socket storage and subflow inspection from sockops/fentry programs. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"bpf_tracing_net.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Local/declared structs: `mptcp_storage`, `sock`, `mptcp_sock`, `tcp_sock`, `bpf_sock`.
- BPF maps:
- `socket_storage_map (BPF_MAP_TYPE_SK_STORAGE)`
- Globals/data symbols: `_license`, `token`, `_sockops`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_skc_to_tcp_sock`, `bpf_core_field_exists`, `bpf_sk_storage_get`, `bpf_skc_to_mptcp_sock`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `sockops`, `fentry/mptcp_pm_new_connection`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `_sockops [SEC("sockops")]`
- `BPF_PROG [SEC("fentry/mptcp_pm_new_connection")]`

## Dependencies
- Depends on libbpf helper/SEC macros, BPF tracing program macros, network tracing type shims.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 88 lines.
- SEC sections: `license`, `.maps`, `sockops`, `fentry/mptcp_pm_new_connection`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
