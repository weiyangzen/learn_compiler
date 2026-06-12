# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_global_ptr_args.c

## Purpose
This file verifies verifier handling of global subprogram pointer argument annotations and trust qualifiers. It focuses on trusted task pointers, nullable and non-null arguments, flavor/local BTF pointer types, untrusted pointer acceptance, and memory pointer variants.

## Important APIs/Data Structures
It declares weak kfuncs `bpf_task_acquire` and `bpf_task_release`, uses `bpf_get_current_task_btf`, `bpf_copy_from_user_task`, `bpf_rdonly_cast`, and `bpf_core_cast`, and defines a local `task_struct___local` preserve-access-index flavor. Several static/global subprograms carry pointer annotations such as nullable, non-null, trusted, and untrusted semantics.

## Control Flow
Programs obtain trusted or acquired task pointers, pass them through global subprogram calls, and verify acceptance or rejection based on annotations. Some paths acquire references and release them conditionally; others pass casted, offset, local-flavor, or untrusted pointers to test type compatibility and trust downgrades.

## Dependencies
The source depends on `vmlinux.h`, libbpf CO-RE and tracing support, task kfunc availability, and verifier interpretation of BTF decl tags on global function parameters. It also depends on reference tracking for acquired task pointers.

## Integration Points
The suite integrates with tracing/syscall-style selftest sections and the verifier harness annotations. It tests cross-function contracts, so its integration surface includes BTF function metadata, kfunc trust rules, and reference release validation.

## Risks
Pointer tag semantics are still a nuanced verifier area; small verifier changes can alter whether a pointer is considered trusted, nullable, refcounted, or an acceptable untrusted memory pointer. Reference leaks and invalid releases are key failure modes.

## Test/Build Signals
Passing signals include accepted nullable/trusted paths with correct release behavior and rejected non-null, bad-tag, bad-type, invalid release, or pointer-offset cases. Build requires BTF and task kfunc declarations to be available.
