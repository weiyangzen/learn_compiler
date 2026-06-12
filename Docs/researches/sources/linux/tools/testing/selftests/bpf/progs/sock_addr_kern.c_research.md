# Research: sources/linux/tools/testing/selftests/bpf/progs/sock_addr_kern.c

## Purpose

`sock_addr_kern.c` is a kernel socket syscall kfunc fixture file in the BPF selftests. It builds BPF bytecode for `syscall` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `syscall`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `init_sock`, `close_sock`, `kernel_connect`, `kernel_bind`, `kernel_listen`, `kernel_sendmsg`, `sock_sendmsg`, `kernel_getsockname`, `kernel_getpeername`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_kfunc_init_sock`, `bpf_kfunc_close_sock`, `bpf_kfunc_call_kernel_connect`, `bpf_kfunc_call_kernel_bind`, `bpf_kfunc_call_kernel_listen`, `bpf_kfunc_call_kernel_sendmsg`, `bpf_kfunc_call_sock_sendmsg`, `bpf_kfunc_call_kernel_getsockname`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `../test_kmods/bpf_testmod_kfunc.h`.
- BPF helpers/kfunc-style calls: `bpf_kfunc_init_sock`, `bpf_kfunc_close_sock`, `bpf_kfunc_call_kernel_connect`, `bpf_kfunc_call_kernel_bind`, `bpf_kfunc_call_kernel_listen`, `bpf_kfunc_call_kernel_sendmsg`, `bpf_kfunc_call_sock_sendmsg`, `bpf_kfunc_call_kernel_getsockname`, `bpf_kfunc_call_kernel_getpeername`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
