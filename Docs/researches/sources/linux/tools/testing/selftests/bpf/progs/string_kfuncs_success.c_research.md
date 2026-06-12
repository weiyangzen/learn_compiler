# Research: sources/linux/tools/testing/selftests/bpf/progs/string_kfuncs_success.c

## Purpose

`string_kfuncs_success.c` is a string helper/kfunc verifier and benchmark coverage file in the BPF selftests. It builds BPF bytecode for `syscall` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `syscall`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: none declared in this file.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_strcmp`, `bpf_strcasecmp`, `bpf_strncasecmp`, `bpf_strchr`, `bpf_strchrnul`, `bpf_strnchr`, `bpf_strrchr`, `bpf_strlen`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `errno.h`.
- BPF helpers/kfunc-style calls: `bpf_strcmp`, `bpf_strcasecmp`, `bpf_strncasecmp`, `bpf_strchr`, `bpf_strchrnul`, `bpf_strnchr`, `bpf_strrchr`, `bpf_strlen`, `bpf_strnlen`, `bpf_strspn`, `bpf_strcspn`, `bpf_strstr`, `bpf_strcasestr`, `bpf_strnstr`, plus 1 more.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
