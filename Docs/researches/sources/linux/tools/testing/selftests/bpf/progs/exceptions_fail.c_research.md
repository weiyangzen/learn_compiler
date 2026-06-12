# Research: sources/linux/tools/testing/selftests/bpf/progs/exceptions_fail.c

## Purpose
BPF exception selftest covering throw/assert/control-flow behavior and verifier-visible failure cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map hmap (BPF_MAP_TYPE_HASH)`
- `program exception_cb_bad_ret_type1 (.maps)`
- `program __exception_cb (?tc)`
- `program __msg (?tc)`
- `program __exception_cb (?fentry/bpf_check)`
- `program __msg (?fentry/bpf_check)`
- `kfunc/ksym bpf_local_irq_restore`
- `kfunc/ksym bpf_local_irq_save`
- `kfunc/ksym bpf_preempt_disable`
- `kfunc/ksym bpf_preempt_enable`
- `kfunc/ksym bpf_rcu_read_lock`
- `kfunc/ksym bpf_rcu_read_unlock`
- `helper bpf_local_irq_restore`
- `helper bpf_local_irq_save`
- `helper bpf_loop`
- `helper bpf_map_lookup_elem`
- `helper bpf_obj_drop`
- `helper bpf_obj_new`
- `helper bpf_preempt_disable`
- `helper bpf_preempt_enable`
- `helper bpf_rbtree_add`
- `helper bpf_rcu_read_lock`
- `helper bpf_rcu_read_unlock`
- `helper bpf_spin_lock`
- `helper bpf_spin_unlock`
- `helper bpf_throw`
- `helper bpf_timer_set_callback`
Type declarations visible in this file include `struct foo`, `struct hmap_elem`.

## Control Flow
- `exception_cb_bad_ret_type1` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `__exception_cb` attaches at `?tc` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `__msg` attaches at `?tc` and calls `bpf_map_lookup_elem`, `bpf_timer_set_callback`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `__exception_cb` attaches at `?fentry/bpf_check` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `__msg` attaches at `?fentry/bpf_check` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- BPF helper/kfunc calls used in the source include `bpf_local_irq_restore`, `bpf_local_irq_save`, `bpf_loop`, `bpf_map_lookup_elem`, `bpf_obj_drop`, `bpf_obj_new`, `bpf_preempt_disable`, `bpf_preempt_enable`, `bpf_rbtree_add`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_spin_lock`, `bpf_spin_unlock`, `bpf_throw`, `bpf_timer_set_callback`, `bpf_local_irq_restore`, `bpf_local_irq_save`, `bpf_preempt_disable`, and 3 more.
- Local preprocessor symbols shape test cases: `private`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `?tc`, `?tc`, `?fentry/bpf_check`, `?fentry/bpf_check`.
- Maps provide the user-space synchronization surface: `hmap (BPF_MAP_TYPE_HASH)`.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- This file is intentionally negative or edge-case oriented; a successful selftest may require verifier rejection for selected programs.
- Reference-counted kptr/cpumask paths must release acquired objects on every branch or the verifier rejects the program.
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Important local macros/constants: `private`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
