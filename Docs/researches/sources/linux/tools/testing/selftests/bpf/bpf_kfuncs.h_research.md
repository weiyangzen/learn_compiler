# Research: sources/linux/tools/testing/selftests/bpf/bpf_kfuncs.h

## Purpose
Declares BPF kfunc prototypes used by selftests for dynptr, socket address, key/signature, xattr, fsverity, and casting operations.

## Important APIs/data structures
Declares dynptr constructors/slice/adjust/clone helpers, `bpf_sock_addr_set_sun_path`, `bpf_sk_assign_tcp_reqsk`, `bpf_cast_to_kern_ctx`, `bpf_rdonly_cast`, file and dentry xattr helpers, fsverity digest retrieval, key lookup/put, and PKCS#7 signature verification.

## Control flow
This header contains declarations only; BPF programs call the kfuncs and the verifier resolves weak `__ksym` availability.

## Dependencies
Requires BPF context types from included kernel/BPF headers and kernel BTF/kfunc registration.

## Integration points
Included by selftest BPF programs that need direct kfunc prototypes not covered by stable helper headers.

## Risks
Kernel support is feature-dependent. Incorrect argument annotations such as `__str`, `__sz`, or initialized dynptr expectations can cause verifier rejection.

## Test/build signals
Compile success verifies prototypes are visible; runtime load success verifies the target kernel exposes the referenced kfuncs.
