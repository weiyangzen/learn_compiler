# Research: sources/linux/tools/testing/selftests/bpf/progs/epilogue_exit.c

## Purpose
BPF selftest source that validates a narrow verifier, helper, or attachment behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_epilogue_exit (struct_ops/test_epilogue_exit)`
- `program SEC (.struct_ops.link)`
- `program __retval (syscall)`
- `helper bpf_kfunc_st_ops_test_epilogue`
Type declarations visible in this file include `struct bpf_testmod_st_ops`.

## Control Flow
- `test_epilogue_exit` attaches at `struct_ops/test_epilogue_exit` and implements the section-specific assertion with direct C logic.
- `SEC` attaches at `.struct_ops.link` and implements the section-specific assertion with direct C logic.
- `__retval` attaches at `syscall` and calls `bpf_kfunc_st_ops_test_epilogue`.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- BPF helper/kfunc calls used in the source include `bpf_kfunc_st_ops_test_epilogue`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `struct_ops/test_epilogue_exit`, `.struct_ops.link`, `syscall`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
