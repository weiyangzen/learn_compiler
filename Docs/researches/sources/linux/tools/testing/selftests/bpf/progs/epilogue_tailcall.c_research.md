# Research: sources/linux/tools/testing/selftests/bpf/progs/epilogue_tailcall.c

## Purpose
BPF selftest source that validates a narrow verifier, helper, or attachment behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map epilogue_map (BPF_MAP_TYPE_PROG_ARRAY)`
- `program test_epilogue_subprog (license)`
- `program test_epilogue_subprog (struct_ops/test_epilogue_subprog)`
- `program SEC (.maps)`
- `program test_epilogue_tailcall (struct_ops/test_epilogue_tailcall)`
- `program SEC (.struct_ops.link)`
- `program syscall_epilogue_tailcall (syscall)`
- `helper bpf_kfunc_st_ops_test_epilogue`
- `helper bpf_tail_call`
Type declarations visible in this file include `struct bpf_testmod_st_ops`, `struct bpf_testmod_st_ops`.

## Control Flow
- `test_epilogue_subprog` attaches at `license` and implements the section-specific assertion with direct C logic.
- `test_epilogue_subprog` attaches at `struct_ops/test_epilogue_subprog` and implements the section-specific assertion with direct C logic.
- `SEC` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `test_epilogue_tailcall` attaches at `struct_ops/test_epilogue_tailcall` and calls `bpf_tail_call`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `SEC` attaches at `.struct_ops.link` and implements the section-specific assertion with direct C logic.
- `syscall_epilogue_tailcall` attaches at `syscall` and calls `bpf_kfunc_st_ops_test_epilogue`.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- BPF helper/kfunc calls used in the source include `bpf_kfunc_st_ops_test_epilogue`, `bpf_tail_call`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `struct_ops/test_epilogue_subprog`, `.maps`, `struct_ops/test_epilogue_tailcall`, `.struct_ops.link`, `syscall`.
- Maps provide the user-space synchronization surface: `epilogue_map (BPF_MAP_TYPE_PROG_ARRAY)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
