# Research: sources/linux/tools/testing/selftests/bpf/progs/htab_update.c

## Purpose
Map selftest focused on hash/array map lookup, update, reuse, or map-in-map behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map htab (BPF_MAP_TYPE_HASH)`
- `program SEC (license)`
- `program SEC (.maps)`
- `program bpf_obj_free_fields (?fentry/bpf_obj_free_fields)`
- `global int pid = 0`
- `global int update_err = 0`
- `helper bpf_get_current_pid_tgid`
- `helper bpf_map_update_elem`
- `helper bpf_obj_free_fields`
Type declarations visible in this file include `struct val`.

## Control Flow
- `SEC` attaches at `license` and implements the section-specific assertion with direct C logic.
- `SEC` attaches at `.maps` and filters or records the current test process; calls `bpf_get_current_pid_tgid`, `bpf_map_update_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `bpf_obj_free_fields` attaches at `?fentry/bpf_obj_free_fields` and filters or records the current test process; calls `bpf_get_current_pid_tgid`, `bpf_map_update_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_current_pid_tgid`, `bpf_map_update_elem`, `bpf_obj_free_fields`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `?fentry/bpf_obj_free_fields`.
- Maps provide the user-space synchronization surface: `htab (BPF_MAP_TYPE_HASH)`.
- Top-level globals such as `int pid`, `int update_err` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
