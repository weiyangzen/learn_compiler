# Research: sources/linux/tools/testing/selftests/bpf/progs/dev_cgroup.c

## Purpose
Cgroup-related BPF selftest covering cgroup storage, cgroup IDs, or cgroup device access decisions. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program bpf_prog1 (cgroup/dev)`
- `helper bpf_prog1`
- `helper bpf_trace_printk`

## Control Flow
- `bpf_prog1` attaches at `cgroup/dev` and reads or mutates context fields; calls `bpf_trace_printk`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<linux/version.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_prog1`, `bpf_trace_printk`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/dev`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<linux/version.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
