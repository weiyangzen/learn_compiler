# Research: sources/linux/tools/testing/selftests/bpf/progs/map_ptr_kern.c
## Purpose
This file is a focused Linux BPF selftest source for kernel-side BPF map pointer layout validation for many map types. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- Key macros/constants: `LOOP_BOUND 0xf`, `MAX_ENTRIES 8`, `HALF_ENTRIES (MAX_ENTRIES >> 1)`, `VERIFY_TYPE(type, func) ({	\`, `VERIFY(expr) ({		\`, `INNER_MAX_ENTRIES 1234`.
- Local/declared structs: `bpf_map`, `bpf_htab`, `bpf_array`, `bpf_stack_map`, `lpm_trie`, `lpm_key`, `bpf_lpm_trie_key_hdr`, `inner_map`, `bpf_dtab`, `bpf_stab`, `bpf_cpu_map`, `xsk_map`, `bpf_shtab`, `bpf_cgroup_storage_map`, `reuseport_array`, `bpf_queue_stack`, `bpf_local_storage_map`, `bpf_ringbuf` and more.
- BPF maps:
- `m_hash (BPF_MAP_TYPE_HASH)`
- `m_array (BPF_MAP_TYPE_ARRAY)`
- `m_prog_array (BPF_MAP_TYPE_PROG_ARRAY)`
- `m_perf_event_array (BPF_MAP_TYPE_PERF_EVENT_ARRAY)`
- `m_percpu_hash (BPF_MAP_TYPE_PERCPU_HASH)`
- `m_percpu_array (BPF_MAP_TYPE_PERCPU_ARRAY)`
- `m_stack_trace (BPF_MAP_TYPE_STACK_TRACE)`
- `m_cgroup_array (BPF_MAP_TYPE_CGROUP_ARRAY)`
- `m_lru_hash (BPF_MAP_TYPE_LRU_HASH)`
- `m_lru_percpu_hash (BPF_MAP_TYPE_LRU_PERCPU_HASH)`
- `m_lpm_trie (BPF_MAP_TYPE_LPM_TRIE)`
- `m_array_of_maps (BPF_MAP_TYPE_ARRAY_OF_MAPS)`
- `m_hash_of_maps (BPF_MAP_TYPE_HASH_OF_MAPS)`
- `m_devmap (BPF_MAP_TYPE_DEVMAP)`
- `m_sockmap (BPF_MAP_TYPE_SOCKMAP)`
- `m_cpumap (BPF_MAP_TYPE_CPUMAP)`
- `m_xskmap (BPF_MAP_TYPE_XSKMAP)`
- `m_sockhash (BPF_MAP_TYPE_SOCKHASH)`
- `m_cgroup_storage (BPF_MAP_TYPE_CGROUP_STORAGE)`
- `m_reuseport_sockarray (BPF_MAP_TYPE_REUSEPORT_SOCKARRAY)`
- Additional entries omitted from this compact report: 6.
- Globals/data symbols: `g_map_type`, `g_line`, `page_size`, `bpf_map_sum_elem_count`, `cg_skb`, `_license`.
- Kfunc/ksym externs:
- `bpf_map_sum_elem_count(struct bpf_map *map) __ksym`
- BPF helper/kfunc calls observed: `bpf_map_sum_elem_count`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_ringbuf_reserve`, `bpf_ringbuf_discard`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `cgroup_skb/egress`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `bpf_map_sum_elem_count`
- `cg_skb [SEC("cgroup_skb/egress")]`

## Dependencies
- Depends on libbpf helper/SEC macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 720 lines.
- SEC sections: `.maps`, `cgroup_skb/egress`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
