# Research: sources/linux/tools/testing/selftests/bpf/progs/exceptions.c

## Purpose
BPF exception selftest covering throw/assert/control-flow behavior and verifier-visible failure cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`
- `program static_func (.maps)`
- `program exception_throw_always_1 (tc)`
- `program exception_throw_always_2 (tc)`
- `program exception_throw_unwind_1 (tc)`
- `program exception_throw_unwind_2 (tc)`
- `program exception_throw_default (tc)`
- `program exception_throw_default_value (tc)`
- `program exception_tail_call_target (tc)`
- `program exception_tail_call (tc)`
- `program exception_throw_from_void_global (tc)`
- `program exception_ext (tc)`
- `program __exception_cb (tc)`
- `program exception_throw_subprog (tc)`
- `program exception_assert_range (tc)`
- `program exception_assert_range_with (tc)`
- `program exception_bad_assert_range (tc)`
- `program exception_bad_assert_range_with (tc)`
- `helper bpf_assert`
- `helper bpf_assert_range`
- `helper bpf_assert_range_with`
- `helper bpf_assert_with`
- `helper bpf_cmp_unlikely`
- `helper bpf_ktime_get_ns`
- `helper bpf_ntohs`
- `helper bpf_tail_call_static`
- `helper bpf_throw`

## Control Flow
- `static_func` attaches at `.maps` and calls `bpf_throw`.
- `exception_throw_always_1` attaches at `tc` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `exception_throw_always_2` attaches at `tc` and reads or mutates context fields.
- `exception_throw_unwind_1` attaches at `tc` and reads or mutates context fields; calls `bpf_ntohs`.
- `exception_throw_unwind_2` attaches at `tc` and reads or mutates context fields; calls `bpf_ntohs`.
- `exception_throw_default` attaches at `tc` and calls `bpf_throw`.
- `exception_throw_default_value` attaches at `tc` and calls `bpf_throw`.
- `exception_tail_call_target` attaches at `tc` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `exception_tail_call` attaches at `tc` and implements the section-specific assertion with direct C logic.
- `exception_throw_from_void_global` attaches at `tc` and has zero-return paths used for filtering, denial, or success depending on attach type.
- The remaining 7 section programs follow the same selftest pattern and broaden coverage across related attach points or failure modes.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_endian.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- BPF helper/kfunc calls used in the source include `bpf_assert`, `bpf_assert_range`, `bpf_assert_range_with`, `bpf_assert_with`, `bpf_cmp_unlikely`, `bpf_ktime_get_ns`, `bpf_ntohs`, `bpf_tail_call_static`, `bpf_throw`.
- Local preprocessor symbols shape test cases: `ETH_P_IP`, `check_assert`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `tc`, `tc`, `tc`, `tc`, `tc`, `tc`, `tc`, `tc`, `tc`, and 7 more.
- Maps provide the user-space synchronization surface: `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_endian.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Important local macros/constants: `ETH_P_IP`, `check_assert`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
