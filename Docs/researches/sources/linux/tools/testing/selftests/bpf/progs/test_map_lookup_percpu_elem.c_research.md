# Research: sources/linux/tools/testing/selftests/bpf/progs/test_map_lookup_percpu_elem.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_map_lookup_percpu_elem.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `sysenter_getuid@tp/syscalls/sys_enter_getuid`; maps `percpu_array_map` (BPF_MAP_TYPE_PERCPU_ARRAY; max 1; key __u32; value __u64); `percpu_hash_map` (BPF_MAP_TYPE_PERCPU_HASH; max 1; key __u64; value __u64); `percpu_lru_hash_map` (BPF_MAP_TYPE_LRU_PERCPU_HASH; max 1; key __u64; value __u64); data types `struct read_percpu_elem_ctx`.

## Control Flow

Control enters through `sysenter_getuid` attached at `tp/syscalls/sys_enter_getuid`. The entry points delegate to local helpers such as `read_percpu_elem_callback` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_map_lookup_percpu_elem`, `bpf_get_current_pid_tgid`, `bpf_loop`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `percpu_array_map`, `percpu_hash_map`, `percpu_lru_hash_map`; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tp/syscalls/sys_enter_getuid`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
