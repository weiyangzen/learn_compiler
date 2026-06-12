# Research: sources/linux/tools/testing/selftests/bpf/progs/exceptions_assert.c

## Purpose
BPF exception selftest covering throw/assert/control-flow behavior and verifier-visible failure cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program __log_level (?tc)`
- `program __msg (?fentry/bpf_check)`
- `helper bpf_assert`
- `helper bpf_assert_range`
- `helper bpf_assert_with`
- `helper bpf_cmp_unlikely`
- `helper bpf_ktime_get_ns`

## Control Flow
- `__log_level` attaches at `?tc` and calls `bpf_assert`, `bpf_cmp_unlikely`, `bpf_ktime_get_ns`.
- `__msg` attaches at `?fentry/bpf_check` and calls `bpf_assert_with`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<limits.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_endian.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- BPF helper/kfunc calls used in the source include `bpf_assert`, `bpf_assert_range`, `bpf_assert_with`, `bpf_cmp_unlikely`, `bpf_ktime_get_ns`.
- Local preprocessor symbols shape test cases: `check_assert`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `?tc`, `?fentry/bpf_check`.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<limits.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_endian.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Important local macros/constants: `check_assert`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
