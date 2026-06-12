# Research: sources/linux/tools/testing/selftests/bpf/progs/fib_lookup.c

## Purpose
Network helper selftest around bpf_fib_lookup routing decisions. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program fib_lookup (tc)`
- `global int fib_lookup_ret = 0`
- `global int lookup_flags = 0`
- `helper bpf_fib_lookup`
Type declarations visible in this file include `struct bpf_fib_lookup`.

## Control Flow
- `fib_lookup` attaches at `tc` and calls `bpf_fib_lookup`.

## Dependencies
- Source-level dependencies are `<linux/types.h>`, `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_fib_lookup`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `tc`.
- Top-level globals such as `int fib_lookup_ret`, `int lookup_flags` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/types.h>`, `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
