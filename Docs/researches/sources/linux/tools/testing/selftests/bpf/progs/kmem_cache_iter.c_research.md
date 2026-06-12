# Research: sources/linux/tools/testing/selftests/bpf/progs/kmem_cache_iter.c
## Purpose
This file is a focused Linux BPF selftest source for kmem_cache iterator output and open-coded cache lookup checks. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_experimental.h"`.
- Key macros/constants: `SLAB_NAME_MAX  32`.
- Local/declared structs: `kmem_cache_result`, `seq_file`, `kmem_cache`.
- BPF maps:
- `slab_hash (BPF_MAP_TYPE_HASH)`
- `slab_result (BPF_MAP_TYPE_ARRAY)`
- Globals/data symbols: `_license`, `task_struct_found`, `kmem_cache_seen`, `open_coded_seen`, `slab_info_collector`, `BPF_PROG`, `open_coded_iter`.
- Kfunc/ksym externs:
- `struct kmem_cache *bpf_get_kmem_cache(u64 addr) __ksym`
- BPF helper/kfunc calls observed: `bpf_get_kmem_cache`, `bpf_map_lookup_elem`, `bpf_probe_read_kernel_str`, `bpf_strncmp`, `bpf_map_update_elem`, `bpf_get_current_task`, `bpf_for_each`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `iter/kmem_cache`, `raw_tp/bpf_test_finish`, `syscall`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `slab_info_collector [SEC("iter/kmem_cache")]`
- `BPF_PROG [SEC("raw_tp/bpf_test_finish")]`
- `open_coded_iter [SEC("syscall")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 108 lines.
- SEC sections: `license`, `.maps`, `iter/kmem_cache`, `raw_tp/bpf_test_finish`, `syscall`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
