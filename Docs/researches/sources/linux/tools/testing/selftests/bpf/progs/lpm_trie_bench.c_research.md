# Research: sources/linux/tools/testing/selftests/bpf/progs/lpm_trie_bench.c
## Purpose
This file is a focused Linux BPF selftest source for LPM trie benchmark operations and deferred map free instrumentation. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<errno.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_misc.h"`, `"bpf_atomic.h"`, `"progs/lpm_trie.h"`.
- Key macros/constants: `BPF_OBJ_NAME_LEN 16U`, `MAX_ENTRIES 100000000`, `NR_LOOPS 10000`.
- Local/declared structs: `bpf_map`, `trie_key`.
- BPF maps:
- `trie_map (BPF_MAP_TYPE_LPM_TRIE)`
- Globals/data symbols: `_license`, `hits`, `duration_ns`, `nr_entries`, `prefixlen`, `random`, `op`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_strncmp`, `bpf_ktime_get_ns`, `bpf_get_prandom_u32`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_loop`, `bpf_printk`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `fentry/bpf_map_free_deferred`, `fexit/bpf_map_free_deferred`, `xdp`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `BPF_PROG [SEC("fentry/bpf_map_free_deferred")]`
- `BPF_PROG [SEC("fexit/bpf_map_free_deferred")]`
- `noop`
- `baseline`
- `lookup`
- `insert`
- `update`
- `delete`
- `BPF_PROG [SEC("xdp")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 230 lines.
- SEC sections: `license`, `.maps`, `fentry/bpf_map_free_deferred`, `fexit/bpf_map_free_deferred`, `xdp`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
