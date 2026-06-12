# Research: sources/linux/tools/testing/selftests/bpf/progs/exceptions_ext.c

## Purpose
BPF exception selftest covering throw/assert/control-flow behavior and verifier-visible failure cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program pfentry (?fentry)`
- `program throwing_fentry (?fentry)`
- `program extension (?freplace)`
- `program __exception_cb (?freplace)`
- `program pfexit (?fexit)`
- `program throwing_fexit (?fexit)`
- `program pfmod_ret (?fmod_ret)`
- `program throwing_fmod_ret (?fmod_ret)`
- `helper bpf_throw`

## Control Flow
- `pfentry` attaches at `?fentry` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `throwing_fentry` attaches at `?fentry` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `extension` attaches at `?freplace` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `__exception_cb` attaches at `?freplace` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `pfexit` attaches at `?fexit` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `throwing_fexit` attaches at `?fexit` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `pfmod_ret` attaches at `?fmod_ret` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `throwing_fmod_ret` attaches at `?fmod_ret` and calls `bpf_throw`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_experimental.h"`.
- BPF helper/kfunc calls used in the source include `bpf_throw`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `?fentry`, `?fentry`, `?freplace`, `?freplace`, `?fexit`, `?fexit`, `?fmod_ret`, `?fmod_ret`.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_experimental.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
