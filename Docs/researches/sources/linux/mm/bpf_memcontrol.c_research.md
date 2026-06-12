# Research: sources/linux/mm/bpf_memcontrol.c

## Purpose

`bpf_memcontrol.c` exposes memory-controller helper kfuncs to BPF programs. It lets BPF acquire/release memory cgroup references and read memcg usage, vm events, memory events, page-state counters, and flushed statistics.

## Important APIs and Data Structures

- Acquire/release kfuncs: `bpf_get_root_mem_cgroup()`, `bpf_get_mem_cgroup()`, and `bpf_put_mem_cgroup()`.
- Read kfuncs: `bpf_mem_cgroup_vm_events()`, `bpf_mem_cgroup_usage()`, `bpf_mem_cgroup_memory_events()`, `bpf_mem_cgroup_page_state()`, and `bpf_mem_cgroup_flush_stats()`.
- BTF registration uses `BTF_KFUNCS_START`, `BTF_ID_FLAGS`, `bpf_memcontrol_kfunc_set`, and `register_btf_kfunc_id_set()`.
- Flags describe BPF verifier semantics such as `KF_ACQUIRE`, `KF_RELEASE`, `KF_RET_NULL`, `KF_RCU`, and `KF_SLEEPABLE`.

## Control Flow

At late init, `bpf_memcontrol_init()` registers the kfunc ID set for `BPF_PROG_TYPE_UNSPEC`. BPF callers can acquire the root memcg, acquire a memcg from a generic cgroup CSS by translating to the memory-controller CSS if needed, read counters or usage, flush stats, and release acquired references. Invalid event or stat indexes return `(unsigned long)-1`.

## Dependencies

The file depends on memory controller internals, BPF kfunc/BTF registration, cgroup CSS lifetime helpers, RCU for cross-controller CSS lookup, page-counter reads, memcg stat/event validation, and late initcall infrastructure.

## Integration Points

The BPF verifier consumes the registered BTF IDs and flags to enforce acquire/release, nullable returns, RCU requirements, and sleepable behavior. Memcg internals provide the underlying counters and cgroup reference management.

## Risks

Reference semantics must match the BTF flags; forgetting to release a memcg acquired by BPF would leak CSS references. `bpf_get_root_mem_cgroup()` intentionally returns the root without `css_get()` even though it has acquire semantics, relying on root lifetime. Cross-controller CSS translation requires RCU protection. Counter index validation is necessary to avoid reading outside memcg arrays.

## Test and Build Signals

Build signals include successful builds with `CONFIG_MEMCG` and `CONFIG_BPF_SYSCALL`, as selected by `mm/Makefile`. Runtime signals include successful kfunc registration, verifier acceptance of valid acquire/release programs, rejection of invalid lifetime usage, correct `NULL` returns when memcg is disabled, and expected counter values from BPF selftests or tracing programs.
