# Research: sources/linux/tools/testing/selftests/bpf/progs/map_kptr_race.c
## Purpose
This file is a focused Linux BPF selftest source for kptr exchange and release race coverage across maps and storage destruction paths. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `map_value`, `prog_test_ref_kfunc`.
- BPF maps:
- `race_hash_map (BPF_MAP_TYPE_HASH)`
- `race_percpu_hash_map (BPF_MAP_TYPE_PERCPU_HASH)`
- `race_sk_ls_map (BPF_MAP_TYPE_SK_STORAGE)`
- Globals/data symbols: `num_of_refs`, `sk_ls_leak_done`, `target_map_id`, `map_freed`, `test_htab_leak`, `test_percpu_htab_leak`, `BPF_PROG`, `target_map_ptr`, `count_ref`, `_license`.
- BPF helper/kfunc calls observed: `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_kfunc_call_test_acquire`, `bpf_kptr_xchg`, `bpf_kfunc_call_test_release`, `bpf_map_delete_elem`, `bpf_map_lookup_percpu_elem`, `bpf_sk_storage_get`, `bpf_sk_storage_delete`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `tc`, `tp_btf/inet_sock_set_state`, `fentry/bpf_map_put`, `fexit/htab_map_free`, `fexit/bpf_sk_storage_map_free`, `syscall`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `test_htab_leak [SEC("tc")]`
- `fill_percpu_kptr`
- `test_percpu_htab_leak [SEC("tc")]`
- `BPF_PROG [SEC("tp_btf/inet_sock_set_state")]`
- `BPF_PROG [SEC("fentry/bpf_map_put")]`
- `BPF_PROG [SEC("fexit/htab_map_free")]`
- `BPF_PROG [SEC("fexit/bpf_sk_storage_map_free")]`
- `count_ref [SEC("syscall")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, BPF selftest kernel module kfunc declarations.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Kptr ownership is sensitive to reference release, RCU/trusted-pointer state, and atomic exchange ordering.
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 197 lines.
- SEC sections: `.maps`, `tc`, `tp_btf/inet_sock_set_state`, `fentry/bpf_map_put`, `fexit/htab_map_free`, `fexit/bpf_sk_storage_map_free`, `syscall`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
