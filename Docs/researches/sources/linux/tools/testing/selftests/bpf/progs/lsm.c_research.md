# Research: sources/linux/tools/testing/selftests/bpf/progs/lsm.c
## Purpose
This file is a focused Linux BPF selftest source for general BPF LSM hook behavior, map access, and sleepable LSM variants. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<errno.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- Local/declared structs: `inner_map`, `outer_arr`, `outer_hash`, `mm_struct`.
- BPF maps:
- `array (BPF_MAP_TYPE_ARRAY)`
- `hash (BPF_MAP_TYPE_HASH)`
- `lru_hash (BPF_MAP_TYPE_LRU_HASH)`
- `percpu_array (BPF_MAP_TYPE_PERCPU_ARRAY)`
- `percpu_hash (BPF_MAP_TYPE_PERCPU_HASH)`
- `lru_percpu_hash (BPF_MAP_TYPE_LRU_PERCPU_HASH)`
- Globals/data symbols: `_license`, `monitored_pid`, `mprotect_count`, `bprm_count`, `BPF_PROG`, `copy_test`.
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_copy_from_user`, `bpf_map_lookup_elem`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `license`, `lsm/file_mprotect`, `lsm.s/bprm_committed_creds`, `lsm/task_free`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `BPF_PROG [SEC("lsm/file_mprotect")]`
- `BPF_PROG [SEC("lsm.s/bprm_committed_creds")]`
- `BPF_PROG [SEC("lsm/task_free") /* lsm/ is ok, lsm.s/ fails */]`
- `BPF_PROG [SEC("fentry.s/" SYS_PREFIX "sys_setdomainname")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 183 lines.
- SEC sections: `.maps`, `license`, `lsm/file_mprotect`, `lsm.s/bprm_committed_creds`, `lsm/task_free`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
