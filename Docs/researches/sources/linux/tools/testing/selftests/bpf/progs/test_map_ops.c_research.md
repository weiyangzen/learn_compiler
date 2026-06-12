# Research: sources/linux/tools/testing/selftests/bpf/progs/test_map_ops.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_map_ops.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `map_update@tp/syscalls/sys_enter_getpid`, `map_delete@tp/syscalls/sys_enter_getppid`, `map_push@tp/syscalls/sys_enter_getuid`, `map_pop@tp/syscalls/sys_enter_geteuid`, `map_peek@tp/syscalls/sys_enter_getgid`, `map_for_each_pass@tp/syscalls/sys_enter_gettid`, `map_for_each_fail@tp/syscalls/sys_enter_getpgid`; maps `hash_map` (BPF_MAP_TYPE_HASH; max 1; key int; value int); `stack_map` (BPF_MAP_TYPE_STACK; max 1; value int); `array_map` (BPF_MAP_TYPE_ARRAY; max 1; key int; value int)`.

## Control Flow

Control enters through `map_update` attached at `tp/syscalls/sys_enter_getpid`; `map_delete` attached at `tp/syscalls/sys_enter_getppid`; `map_push` attached at `tp/syscalls/sys_enter_getuid`; `map_pop` attached at `tp/syscalls/sys_enter_geteuid`; `map_peek` attached at `tp/syscalls/sys_enter_getgid`; `map_for_each_pass` attached at `tp/syscalls/sys_enter_gettid`; `map_for_each_fail` attached at `tp/syscalls/sys_enter_getpgid`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_get_current_pid_tgid`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_map_push_elem`, `bpf_map_pop_elem`, `bpf_map_peek_elem`, `bpf_for_each_map_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `hash_map`, `stack_map`, `array_map`; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tp/syscalls/sys_enter_getpid`, `tp/syscalls/sys_enter_getppid`, `tp/syscalls/sys_enter_getuid`, `tp/syscalls/sys_enter_geteuid`, `tp/syscalls/sys_enter_getgid`, `tp/syscalls/sys_enter_gettid`, `tp/syscalls/sys_enter_getpgid`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
