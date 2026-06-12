# Research: sources/linux/tools/testing/selftests/bpf/map_tests/sk_storage_map.c

## Purpose

`sk_storage_map.c` validates socket local storage maps. It covers basic update/lookup/delete semantics, spin-lock-aware value access with BTF metadata, invalid map creation attributes, and stress cases where sockets are closed or storage values are updated/deleted concurrently.

## Important APIs and Data Structures

Global controls track thread completion, errors, socket counts, thread counts, runtime, and the shared `sk_storage_map` fd. `load_btf()` builds raw BTF describing a value with `struct bpf_spin_lock` and counter fields. `create_sk_storage_map()` creates `BPF_MAP_TYPE_SK_STORAGE` using `bpf_map_create_opts` with BTF type IDs. Stress helpers include `insert_close_thread()`, `update_thread()`, `delete_thread()`, and wait/notify helpers around global counters.

## Control Flow

`test_sk_storage_map()` optionally reads environment variables to select a subtest and tune runtime/thread counts. The basic test loads BTF, creates a socket and storage map, checks `BPF_NOEXIST`, `BPF_EXIST`, `BPF_F_LOCK`, lookup flags, duplicate insert behavior, deletion, and invalid map attributes. Stress-free creates many sockets per thread, attaches storage, closes sockets, and waits for map cleanup. Stress-change runs update and delete threads against socket storage for a fixed runtime.

## Dependencies

The file depends on libbpf map APIs, raw BTF construction helpers from `test_btf.h`, socket syscalls, pthreads, signals, resource limits, and `test_maps.h`. It requires kernel support for socket local storage and BPF spin-lock value metadata.

## Integration Points

The selftest entry point plugs into the map test runner and can be filtered through `BPF_SK_STORAGE_MAP_TEST_NAME`. It integrates BPF map operations with live socket file descriptors, making the socket lifetime and map lifetime relationship observable from user space.

## Risks

The stress tests are timing-sensitive and resource-sensitive, especially file descriptor limits and socket churn. BTF layout constants are handcrafted, so changes in expected value shape or spin-lock rules can break creation. Global thread counters use atomic builtins but still require careful stop/error handling to avoid hangs.

## Test and Build Signals

Passing signals include successful BTF load, valid map creation, correct lock-aware lookup results, expected `EEXIST`, `ENOENT`, and `EINVAL` failures, and no thread error counters during stress runs. Environment variables provide additional runtime signal by scaling thread count, sockets per thread, and runtime.
