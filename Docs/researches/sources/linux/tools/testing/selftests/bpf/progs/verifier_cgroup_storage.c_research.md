# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_cgroup_storage.c

## Purpose
This verifier selftest exercises `bpf_get_local_storage()` for cgroup local storage maps. It covers valid access and rejection cases for regular and per-CPU cgroup storage, including wrong map type, invalid pseudo map fd, out-of-bounds value access, negative offsets, and non-zero helper flags.

## Important APIs/Data Structures
The file defines `cgroup_storage` as `BPF_MAP_TYPE_CGROUP_STORAGE`, `percpu_cgroup_storage` as `BPF_MAP_TYPE_PERCPU_CGROUP_STORAGE`, and `map_hash_8b` as a negative-control `BPF_MAP_TYPE_HASH`. All test programs are naked assembly programs in `SEC("cgroup/skb")` and use `bpf_get_local_storage` plus explicit map relocations through `__imm_addr` or raw `BPF_PSEUDO_MAP_FD` instructions.

## Control Flow
Each case loads a map reference into `r1`, prepares flags in `r2`, calls `bpf_get_local_storage`, then either reads/writes within the returned value or deliberately computes an invalid value pointer. The valid cases store and reload from offset zero and return zero. Invalid cases stop at helper argument validation or at map-value bounds checking.

## Dependencies
It depends on kernel BPF UAPI definitions, libbpf helper macros, `filter.h` raw instruction helpers, and `bpf_misc.h` verifier-test annotations. Runtime behavior depends on cgroup/skb program support and the verifier's cgroup local storage helper model.

## Integration Points
The tests integrate with the BPF selftest verifier harness through `__description`, `__success`, `__failure`, `__msg`, `__success_unpriv`, and `__failure_unpriv` annotations. The map definitions are used by libbpf skeleton generation and by the inline assembly relocation macros.

## Risks
These tests are sensitive to exact verifier diagnostic strings such as map type rejection and value bounds messages. Changes to local storage helper flags, map value-size validation, or unprivileged pointer leak policy can require annotation updates even if the underlying security property remains intact.

## Test/Build Signals
Expected signals are two successful load paths for cgroup and per-CPU cgroup storage and ten verifier rejections. Some cases are alignment-mode sensitive through `BPF_F_ANY_ALIGNMENT`; unprivileged expectations differ where pointer leak checks fire before privileged helper diagnostics.
