# Research: sources/linux/kernel/bpf/cpumask.c

## Purpose

`cpumask.c` exposes refcounted, mutable CPU masks to BPF programs through kfuncs. It wraps kernel `cpumask_t` operations in verifier-visible APIs, manages object allocation with the BPF memory allocator, and registers destructor metadata for `struct bpf_cpumask` kptr use.

## Important APIs/Data Structures

- `struct bpf_cpumask`: first member is embedded `cpumask_t`, followed by `refcount_t usage`, allowing casts to `struct cpumask *`.
- `bpf_cpumask_create()`, `bpf_cpumask_acquire()`, `bpf_cpumask_release()`, and `bpf_cpumask_release_dtor()`: allocation and reference lifecycle.
- Query kfuncs: `bpf_cpumask_first()`, `bpf_cpumask_first_zero()`, `bpf_cpumask_first_and()`, `bpf_cpumask_test_cpu()`, `bpf_cpumask_equal()`, `bpf_cpumask_intersects()`, `bpf_cpumask_subset()`, `bpf_cpumask_empty()`, `bpf_cpumask_full()`, `bpf_cpumask_any_distribute()`, `bpf_cpumask_any_and_distribute()`, and `bpf_cpumask_weight()`.
- Mutation kfuncs: `bpf_cpumask_set_cpu()`, `bpf_cpumask_clear_cpu()`, `bpf_cpumask_test_and_set_cpu()`, `bpf_cpumask_test_and_clear_cpu()`, `bpf_cpumask_setall()`, `bpf_cpumask_clear()`, `bpf_cpumask_and()`, `bpf_cpumask_or()`, `bpf_cpumask_xor()`, `bpf_cpumask_copy()`, and `bpf_cpumask_populate()`.
- Registration: `cpumask_kfunc_btf_ids`, `cpumask_kfunc_set`, `cpumask_dtor_ids`, and `cpumask_kfunc_init()`.

## Control Flow

At late init, `cpumask_kfunc_init()` initializes a BPF memory allocator cache for `struct bpf_cpumask`, registers the kfunc set for tracing, struct_ops, and syscall programs, and registers the destructor kfunc for `struct bpf_cpumask`. `bpf_cpumask_create()` allocates and zeroes an object, verifies `cpumask` is at offset zero, and starts the refcount at one. Acquire increments the refcount; release decrements it and frees through `bpf_mem_cache_free_rcu()` on the final reference.

Most kfuncs are thin wrappers around kernel cpumask operations. CPU-index operations first call `cpu_valid(cpu)`, which checks `cpu < nr_cpu_ids`; invalid CPUs are ignored or return false. `bpf_cpumask_populate()` copies a raw bit pattern from BPF memory into a cpumask after ensuring the source is large enough for `nr_cpu_ids` and, on architectures without efficient unaligned access, suitably aligned.

## Dependencies

The implementation depends on `<linux/cpumask.h>`, BTF/kfunc registration, the BPF memory allocator, refcounting, RCU-safe frees, and verifier kfunc flags such as `KF_ACQUIRE`, `KF_RELEASE`, `KF_RET_NULL`, and `KF_RCU`.

## Integration Points

BPF programs can store acquired `struct bpf_cpumask *` objects as kptrs in maps and release them explicitly or through registered destructors. The registered kfunc set is available to tracing, struct_ops, and syscall BPF program types. Because `struct bpf_cpumask` begins with `cpumask_t`, APIs accepting `const struct cpumask *` can safely receive mutable BPF cpumask objects for read-only operations.

## Risks

The offset-zero cast is a central invariant; changing `struct bpf_cpumask` layout would break read-only cpumask compatibility. Refcount misuse by verifier or kptr paths could leak or prematurely free objects, though kfunc flags are intended to enforce ownership. CPU validity uses `nr_cpu_ids`, not necessarily `cpu_possible()`, so semantics follow cpumask helpers rather than cpumap's stricter destination checks. `bpf_cpumask_populate()` exposes raw bitmap import and must preserve size/alignment checks across architectures.

## Test/Build Signals

Tests should cover create NULL handling, acquire/release and map kptr destructor behavior, CPU operations with valid and invalid CPU ids, all set/clear/logical/query wrappers, random distribute behavior on empty and non-empty masks, raw populate with too-small and misaligned buffers, and kfunc availability for the registered program types. Build signals include BTF id generation and BPF memory allocator initialization.
