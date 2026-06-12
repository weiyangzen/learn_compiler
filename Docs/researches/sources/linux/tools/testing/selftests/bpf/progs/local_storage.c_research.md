# Research: sources/linux/tools/testing/selftests/bpf/progs/local_storage.c
## Purpose
This file is a focused Linux BPF selftest source for BPF local storage map behavior across supported attachment contexts. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Key macros/constants: `DUMMY_STORAGE_VALUE 0xdeadbeef`.
- Local/declared structs: `local_storage`, `inode`, `task_struct`, `sock`.
- BPF maps:
- `inode_storage_map (BPF_MAP_TYPE_INODE_STORAGE)`
- `sk_storage_map (BPF_MAP_TYPE_SK_STORAGE)`
- `sk_storage_map2 (BPF_MAP_TYPE_SK_STORAGE)`
- `task_storage_map (BPF_MAP_TYPE_TASK_STORAGE)`
- `task_storage_map2 (BPF_MAP_TYPE_TASK_STORAGE)`
- Globals/data symbols: `_license`, `monitored_pid`, `inode_storage_result`, `sk_storage_result`, `task_storage_result`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_task_storage_delete`, `bpf_inode_storage_get`, `bpf_inode_storage_delete`, `bpf_sk_storage_get`, `bpf_sk_storage_delete`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `lsm/inode_unlink`, `lsm.s/inode_rename`, `lsm.s/socket_bind`, `lsm.s/socket_post_create`, `lsm.s/bprm_committed_creds`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `BPF_PROG [SEC("lsm/inode_unlink")]`
- `BPF_PROG [SEC("lsm.s/inode_rename")]`
- `BPF_PROG [SEC("lsm.s/socket_bind")]`
- `BPF_PROG [SEC("lsm.s/socket_post_create")]`
- `BPF_PROG [SEC("lsm.s/bprm_committed_creds")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 213 lines.
- SEC sections: `license`, `.maps`, `lsm/inode_unlink`, `lsm.s/inode_rename`, `lsm.s/socket_bind`, `lsm.s/socket_post_create`, `lsm.s/bprm_committed_creds`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
