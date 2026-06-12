# Research: sources/linux/tools/testing/selftests/bpf/progs/dynptr_fail.c

## Purpose
BPF dynptr verifier/runtime selftest covering dynptr creation, slicing, adjustment, copying, and error handling. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map array_map1 (BPF_MAP_TYPE_ARRAY)`
- `map array_map2 (BPF_MAP_TYPE_ARRAY)`
- `map array_map3 (BPF_MAP_TYPE_ARRAY)`
- `map array_map4 (BPF_MAP_TYPE_ARRAY)`
- `map ringbuf (BPF_MAP_TYPE_RINGBUF)`
- `program get_map_val_dynptr (.maps)`
- `program __msg (?raw_tp)`
- `program __msg (?tc)`
- `program dynptr_overwrite_unref (?raw_tp)`
- `program dynptr_invalidate_slice_success (?raw_tp)`
- `program __msg (?xdp)`
- `program skb_invalid_ctx_fentry (?xdp)`
- `program skb_invalid_ctx_fentry (?raw_tp)`
- `program skb_invalid_ctx_fentry (fentry/skb_tx_error)`
- `program skb_invalid_ctx_fexit (fexit/skb_tx_error)`
- `program __msg (cgroup_skb/ingress)`
- `program __msg (?cgroup_skb/egress)`
- `program dynptr_overwrite_ref_with_clone (?raw_tp)`
- `program dynptr_overwrite_clone_with_original (?raw_tp)`
- `program dynptr_overwrite_ref_clone_slice_valid (?raw_tp)`
- `global int err, val`
- `helper bpf_dynptr_adjust`
- `helper bpf_dynptr_clone`
- `helper bpf_dynptr_data`
- `helper bpf_dynptr_from_mem`
- `helper bpf_dynptr_from_skb`
- `helper bpf_dynptr_from_skb_meta`
- `helper bpf_dynptr_from_xdp`
- `helper bpf_dynptr_is_null`
- `helper bpf_dynptr_is_rdonly`
- `helper bpf_dynptr_read`
- `helper bpf_dynptr_size`
- `helper bpf_dynptr_slice`
- `helper bpf_dynptr_slice_rdwr`
- `helper bpf_dynptr_write`
- `helper bpf_get_current_comm`
- `helper bpf_loop`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
- `helper bpf_ringbuf_discard_dynptr`
- `helper bpf_ringbuf_reserve_dynptr`
- `helper bpf_ringbuf_submit`
- `helper bpf_ringbuf_submit_dynptr`
- `helper bpf_skb_pull_data`
- `helper bpf_strncmp`
- `helper bpf_this_cpu_ptr`
- `helper bpf_xdp_adjust_head`
Type declarations visible in this file include `struct test_info`, `struct sample`, `struct bpf_dynptr`.

## Control Flow
- `get_map_val_dynptr` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `__msg` attaches at `?raw_tp` and calls `bpf_ringbuf_reserve_dynptr`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `__msg` attaches at `?tc` and calls `bpf_dynptr_from_skb`, `bpf_dynptr_slice_rdwr`.
- `dynptr_overwrite_unref` attaches at `?raw_tp` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `dynptr_invalidate_slice_success` attaches at `?raw_tp` and calls `bpf_dynptr_data`.
- `__msg` attaches at `?xdp` and calls `bpf_dynptr_from_xdp`, `bpf_dynptr_slice`, `bpf_xdp_adjust_head`.
- `skb_invalid_ctx_fentry` attaches at `?xdp` and calls `bpf_dynptr_from_skb`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `skb_invalid_ctx_fentry` attaches at `?raw_tp` and calls `bpf_dynptr_from_skb_meta`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `skb_invalid_ctx_fentry` attaches at `fentry/skb_tx_error` and calls `bpf_dynptr_from_skb`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `skb_invalid_ctx_fexit` attaches at `fexit/skb_tx_error` and calls `bpf_dynptr_from_skb`; has zero-return paths used for filtering, denial, or success depending on attach type.
- The remaining 5 section programs follow the same selftest pattern and broaden coverage across related attach points or failure modes.

## Dependencies
- Source-level dependencies are `<errno.h>`, `<string.h>`, `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<linux/if_ether.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`.
- BPF helper/kfunc calls used in the source include `bpf_dynptr_adjust`, `bpf_dynptr_clone`, `bpf_dynptr_data`, `bpf_dynptr_from_mem`, `bpf_dynptr_from_skb`, `bpf_dynptr_from_skb_meta`, `bpf_dynptr_from_xdp`, `bpf_dynptr_is_null`, `bpf_dynptr_is_rdonly`, `bpf_dynptr_read`, `bpf_dynptr_size`, `bpf_dynptr_slice`, `bpf_dynptr_slice_rdwr`, `bpf_dynptr_write`, `bpf_get_current_comm`, `bpf_loop`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, and 8 more.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `?raw_tp`, `?tc`, `?raw_tp`, `?raw_tp`, `?xdp`, `?xdp`, `?raw_tp`, `fentry/skb_tx_error`, `fexit/skb_tx_error`, and 5 more.
- Maps provide the user-space synchronization surface: `array_map1 (BPF_MAP_TYPE_ARRAY)`, `array_map2 (BPF_MAP_TYPE_ARRAY)`, `array_map3 (BPF_MAP_TYPE_ARRAY)`, `array_map4 (BPF_MAP_TYPE_ARRAY)`, `ringbuf (BPF_MAP_TYPE_RINGBUF)`.
- Top-level globals such as `int err, val` are intended for skeleton-side setup or result inspection when not declared constant test data.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- This file is intentionally negative or edge-case oriented; a successful selftest may require verifier rejection for selected programs.
- Dynptr tests are sensitive to read-only backing storage, bounds, flags, and required submit/discard cleanup for ring-buffer reservations.
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<errno.h>`, `<string.h>`, `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<linux/if_ether.h>`, `"bpf_misc.h"`, `"bpf_kfuncs.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
