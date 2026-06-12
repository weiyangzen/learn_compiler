# Research: sources/linux/tools/testing/selftests/bpf/progs/pro_epilogue_goto_start.c

## Purpose

`pro_epilogue_goto_start.c` is a struct_ops prologue/epilogue coverage file in the BPF selftests. It builds BPF bytecode for `struct_ops/test_prologue_goto_start`, `struct_ops/test_epilogue_goto_start`, `struct_ops/test_pro_epilogue_goto_start`, `.struct_ops.link`, `syscall` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `struct_ops/test_prologue_goto_start`, `struct_ops/test_epilogue_goto_start`, `struct_ops/test_pro_epilogue_goto_start`, `.struct_ops.link`, `syscall`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `syscall_prologue_goto_start`, `syscall_epilogue_goto_start`, `syscall_pro_epilogue_goto_start`.
- Local types: `bpf_testmod_st_ops`.

## Control Flow

At runtime the loader attaches the program sections (`struct_ops/test_prologue_goto_start`, `struct_ops/test_epilogue_goto_start`, `struct_ops/test_pro_epilogue_goto_start`, `.struct_ops.link`, `syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_kfunc_st_ops_test_prologue`, `bpf_kfunc_st_ops_test_epilogue`, `bpf_kfunc_st_ops_test_pro_epilogue`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`, `../test_kmods/bpf_testmod.h`, `../test_kmods/bpf_testmod_kfunc.h`.
- BPF helpers/kfunc-style calls: `bpf_kfunc_st_ops_test_prologue`, `bpf_kfunc_st_ops_test_epilogue`, `bpf_kfunc_st_ops_test_pro_epilogue`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`struct_ops/test_prologue_goto_start`, `struct_ops/test_epilogue_goto_start`, `struct_ops/test_pro_epilogue_goto_start`, `.struct_ops.link`, `syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
