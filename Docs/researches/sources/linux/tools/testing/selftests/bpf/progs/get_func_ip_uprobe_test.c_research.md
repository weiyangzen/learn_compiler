# Research: sources/linux/tools/testing/selftests/bpf/progs/get_func_ip_uprobe_test.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program SEC (license)`
- `global unsigned long uprobe_trigger_body`
- `global __u64 test1_result = 0`
- `helper bpf_get_func_ip`

## Control Flow
- `SEC` attaches at `license` and calls `bpf_get_func_ip`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_func_ip`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`.
- Top-level globals such as `unsigned long uprobe_trigger_body`, `__u64 test1_result` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
