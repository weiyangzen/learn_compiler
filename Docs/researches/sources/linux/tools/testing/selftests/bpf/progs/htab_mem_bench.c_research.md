# Research: sources/linux/tools/testing/selftests/bpf/progs/htab_mem_bench.c

## Purpose
Map selftest focused on hash/array map lookup, update, reuse, or map-in-map behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map htab (BPF_MAP_TYPE_HASH)`
- `program write_htab (.maps)`
- `program write_htab (license)`
- `program overwrite (?tp/syscalls/sys_enter_getpgid)`
- `program batch_add_batch_del (?tp/syscalls/sys_enter_getpgid)`
- `program add_only (?tp/syscalls/sys_enter_getpgid)`
- `program del_only (?tp/syscalls/sys_enter_getppid)`
- `global unsigned char zeroed_value[4096]`
- `global unsigned int nr_thread = 0`
- `global long op_cnt = 0`
- `helper bpf_get_smp_processor_id`
- `helper bpf_loop`
- `helper bpf_map_delete_elem`
- `helper bpf_map_update_elem`
Type declarations visible in this file include `struct update_ctx`.

## Control Flow
- `write_htab` attaches at `.maps` and reads or mutates context fields; calls `bpf_map_update_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `write_htab` attaches at `license` and reads or mutates context fields; calls `bpf_map_update_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `overwrite` attaches at `?tp/syscalls/sys_enter_getpgid` and calls `bpf_get_smp_processor_id`, `bpf_loop`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `batch_add_batch_del` attaches at `?tp/syscalls/sys_enter_getpgid` and calls `bpf_get_smp_processor_id`, `bpf_loop`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `add_only` attaches at `?tp/syscalls/sys_enter_getpgid` and calls `bpf_get_smp_processor_id`, `bpf_loop`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `del_only` attaches at `?tp/syscalls/sys_enter_getppid` and calls `bpf_get_smp_processor_id`, `bpf_loop`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<stdbool.h>`, `<errno.h>`, `<linux/types.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_smp_processor_id`, `bpf_loop`, `bpf_map_delete_elem`, `bpf_map_update_elem`.
- Local preprocessor symbols shape test cases: `OP_BATCH`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `license`, `?tp/syscalls/sys_enter_getpgid`, `?tp/syscalls/sys_enter_getpgid`, `?tp/syscalls/sys_enter_getpgid`, `?tp/syscalls/sys_enter_getppid`.
- Maps provide the user-space synchronization surface: `htab (BPF_MAP_TYPE_HASH)`.
- Top-level globals such as `unsigned char zeroed_value[4096]`, `unsigned int nr_thread`, `long op_cnt` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<stdbool.h>`, `<errno.h>`, `<linux/types.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Important local macros/constants: `OP_BATCH`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
