# Research: sources/linux/tools/testing/selftests/bpf/progs/dynptr_success.c

## Purpose
BPF dynptr verifier/runtime selftest covering dynptr creation, slicing, adjustment, copying, and error handling. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map ringbuf (BPF_MAP_TYPE_RINGBUF)`
- `map array_map (BPF_MAP_TYPE_ARRAY)`
- `program SEC (license)`
- `program SEC (.maps)`
- `program test_read_write (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_data (?tp/syscalls/sys_enter_nanosleep)`
- `program test_ringbuf (?tp/syscalls/sys_enter_nanosleep)`
- `program test_skb_readonly (?cgroup_skb/egress)`
- `program test_dynptr_skb_data (?cgroup_skb/egress)`
- `program test_dynptr_skb_meta_data (?tc)`
- `program test_dynptr_skb_meta_flags (?tc)`
- `program test_adjust (tp/syscalls/sys_enter_nanosleep)`
- `program test_adjust_err (tp/syscalls/sys_enter_nanosleep)`
- `program test_zero_size_dynptr (tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_is_null (tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_is_rdonly (cgroup_skb/egress)`
- `program test_dynptr_clone (cgroup_skb/egress)`
- `program test_dynptr_skb_tp_btf (?cgroup_skb/egress)`
- `program test_dynptr_skb_tp_btf (tp_btf/kfree_skb)`
- `program test_dynptr_copy (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_copy_xdp (xdp)`
- `program test_dynptr_memset_zero (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_memset_notzero (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_memset_zero_offset (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_memset_zero_adjusted (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_memset_overflow (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_memset_overflow_offset (?tp/syscalls/sys_enter_nanosleep)`
- `program test_dynptr_memset_readonly (?cgroup_skb/egress)`
- `program test_dynptr_memset_xdp_chunks (xdp)`
- `program test_probe_read_user_dynptr (xdp)`
- `program test_probe_read_kernel_dynptr (xdp)`
- `program test_probe_read_user_str_dynptr (xdp)`
- `program test_probe_read_kernel_str_dynptr (xdp)`
- `global int pid, err, val`
- `global char expected_str[384]`
- `global __u32 test_len[7] = {0, 0, 1, 2, 255, 256, 257}`
- `helper bpf_copy_data_from_user_task`
- `helper bpf_copy_data_from_user_task_str`
- `helper bpf_copy_from_user_task_dynptr`
- `helper bpf_copy_from_user_task_str_dynptr`
- `helper bpf_dynptr_adjust`
- `helper bpf_dynptr_clone`
- `helper bpf_dynptr_copy`
- `helper bpf_dynptr_data`
- `helper bpf_dynptr_from_mem`
- `helper bpf_dynptr_from_skb`
- `helper bpf_dynptr_from_skb_meta`
- `helper bpf_dynptr_from_xdp`
- `helper bpf_dynptr_is_null`
- `helper bpf_dynptr_is_rdonly`
- `helper bpf_dynptr_memset`
- `helper bpf_dynptr_read`
- `helper bpf_dynptr_size`
- `helper bpf_dynptr_slice`
- `helper bpf_dynptr_write`
- `helper bpf_for`
- `helper bpf_get_current_pid_tgid`
- `helper bpf_get_current_task_btf`
- `helper bpf_loop`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
- `helper bpf_memcmp`
- `helper bpf_probe_read_kernel`
- `helper bpf_read_dynptr_fn`
- `helper bpf_ringbuf_discard_dynptr`
- `helper bpf_ringbuf_reserve_dynptr`
Type declarations visible in this file include `struct ringbuf_sample`.

## Control Flow
- `SEC` attaches at `license` and filters or records the current test process.
- `SEC` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `test_read_write` attaches at `?tp/syscalls/sys_enter_nanosleep` and filters or records the current test process; records status in global `err`; calls `bpf_dynptr_read`, `bpf_dynptr_write`, `bpf_get_current_pid_tgid`, `bpf_ringbuf_discard_dynptr`, `bpf_ringbuf_reserve_dynptr`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_dynptr_data` attaches at `?tp/syscalls/sys_enter_nanosleep` and filters or records the current test process; records status in global `err`; calls `bpf_dynptr_data`, `bpf_dynptr_from_mem`, `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, and 1 more; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_ringbuf` attaches at `?tp/syscalls/sys_enter_nanosleep` and filters or records the current test process; records status in global `err`; calls `bpf_dynptr_data`, `bpf_get_current_pid_tgid`, `bpf_loop`, `bpf_ringbuf_discard_dynptr`, `bpf_ringbuf_reserve_dynptr`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_skb_readonly` attaches at `?cgroup_skb/egress` and records status in global `err`; calls `bpf_dynptr_from_skb`, `bpf_dynptr_write`.
- `test_dynptr_skb_data` attaches at `?cgroup_skb/egress` and records status in global `err`; calls `bpf_dynptr_data`, `bpf_dynptr_from_skb`.
- `test_dynptr_skb_meta_data` attaches at `?tc` and records status in global `err`; calls `bpf_dynptr_data`, `bpf_dynptr_from_skb_meta`.
- `test_dynptr_skb_meta_flags` attaches at `?tc` and records status in global `err`; calls `bpf_dynptr_from_skb_meta`, `bpf_dynptr_read`, `bpf_dynptr_write`.
- `test_adjust` attaches at `tp/syscalls/sys_enter_nanosleep` and filters or records the current test process; records status in global `err`; calls `bpf_dynptr_adjust`, `bpf_dynptr_size`, `bpf_get_current_pid_tgid`, `bpf_ringbuf_discard_dynptr`, `bpf_ringbuf_reserve_dynptr`; has zero-return paths used for filtering, denial, or success depending on attach type.
- The remaining 21 section programs follow the same selftest pattern and broaden coverage across related attach points or failure modes.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<string.h>`, `<stdbool.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"errno.h"`.
- BPF helper/kfunc calls used in the source include `bpf_copy_data_from_user_task`, `bpf_copy_data_from_user_task_str`, `bpf_copy_from_user_task_dynptr`, `bpf_copy_from_user_task_str_dynptr`, `bpf_dynptr_adjust`, `bpf_dynptr_clone`, `bpf_dynptr_copy`, `bpf_dynptr_data`, `bpf_dynptr_from_mem`, `bpf_dynptr_from_skb`, `bpf_dynptr_from_skb_meta`, `bpf_dynptr_from_xdp`, `bpf_dynptr_is_null`, `bpf_dynptr_is_rdonly`, `bpf_dynptr_memset`, `bpf_dynptr_read`, `bpf_dynptr_size`, `bpf_dynptr_slice`, and 14 more.
- Local preprocessor symbols shape test cases: `PAGE_SIZE_64K`, `DYNPTR_MEMSET_VAL`, `min_t`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `?tp/syscalls/sys_enter_nanosleep`, `?tp/syscalls/sys_enter_nanosleep`, `?tp/syscalls/sys_enter_nanosleep`, `?cgroup_skb/egress`, `?cgroup_skb/egress`, `?tc`, `?tc`, `tp/syscalls/sys_enter_nanosleep`, and 21 more.
- Maps provide the user-space synchronization surface: `ringbuf (BPF_MAP_TYPE_RINGBUF)`, `array_map (BPF_MAP_TYPE_ARRAY)`.
- Top-level globals such as `int pid, err, val`, `char expected_str[384]`, `__u32 test_len[7]` are intended for skeleton-side setup or result inspection when not declared constant test data.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- Dynptr tests are sensitive to read-only backing storage, bounds, flags, and required submit/discard cleanup for ring-buffer reservations.
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<string.h>`, `<stdbool.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"errno.h"`.
- Important local macros/constants: `PAGE_SIZE_64K`, `DYNPTR_MEMSET_VAL`, `min_t`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
