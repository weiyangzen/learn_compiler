# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_testmod_kfunc.h

## Purpose
This header declares BPF-callable kfunc prototypes and shared kfunc argument structs for `bpf_testmod`. It is usable from both kernel module code and BPF program code, with conditional definitions for `__KERNEL__`.

## Important APIs/Data Structures
The file defines test structures such as `prog_test_member`, `prog_test_ref_kfunc`, pass/fail argument structs, socket argument wrappers (`init_sock_args`, `addr_args`, `sendmsg_args`), and `bpf_testmod_ctx`. It declares acquire/release/ref kfuncs, memory-length kfuncs, signed/unsigned argument kfuncs, sleepable socket wrappers, dynptr/trusted/RCU kfuncs, struct_ops helper kfuncs, implicit-argument kfuncs, and context-trigger helpers.

## Control Flow
There is no runtime flow in the header. It supplies prototypes marked with `__ksym` for BPF program linking and ordinary declarations for kernel builds.

## Dependencies
For non-kernel builds it includes `vmlinux.h` and `bpf_helpers.h`; kernel builds define `__ksym` locally and provide some struct definitions directly. It depends on kernel type names such as `struct sock`, `struct __sk_buff`, `struct bpf_dynptr`, `struct task_struct`, and `struct vm_area_struct`.

## Integration Points
BPF programs include this header to call kfuncs implemented in `bpf_testmod.c`. The signatures must match BTF registration flags in the module so the verifier can enforce acquire/release, nullable, sleepable, RCU, and implicit-argument semantics.

## Risks
Prototype drift between this header and `bpf_testmod.c` will break BTF/kfunc resolution or verifier type checking. Conditional kernel/non-kernel definitions must stay layout-compatible for shared structs.

## Test/Build Signals
Build success of BPF programs and the module validates declarations. Runtime kfunc selftests provide the stronger signal by loading programs that call these prototypes under expected verifier rules.
