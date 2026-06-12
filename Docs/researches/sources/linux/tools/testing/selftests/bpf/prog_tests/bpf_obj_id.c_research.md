# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_obj_id.c

## Purpose

This file validates BPF object id enumeration and info queries for programs, maps, and links. It confirms invalid id lookup behavior, checks metadata returned by `*_get_info_by_fd()`, and walks global ids with `*_get_next_id()`.

## Important APIs/data structures

- Object file: `./test_obj_id.bpf.o`.
- Libbpf APIs: `bpf_prog_test_load()`, `bpf_object__find_program_by_name()`, `bpf_program__attach()`, `bpf_object__close()`, and `bpf_find_map()`.
- BPF UAPI APIs: `bpf_prog_get_fd_by_id()`, `bpf_map_get_fd_by_id()`, `bpf_link_get_fd_by_id()`, `bpf_prog_get_next_id()`, `bpf_map_get_next_id()`, `bpf_link_get_next_id()`, and the three `*_get_info_by_fd()` calls.
- Info structures: `struct bpf_prog_info`, `struct bpf_map_info`, `struct bpf_link_info`, plus arrays for map ids and instruction dumps.

## Control flow

`serial_test_bpf_obj_id()` first verifies that id zero cannot be resolved for programs, maps, or links and returns `ENOENT`. It then loads two instances of the same raw tracepoint BPF object, updates each map with a magic value, attaches each program, and records map, program, and link info. Program info checks include type, name, map ids, translated instructions, optional JIT data, load time, and creator uid. Link info checks raw tracepoint type, program id, and tracepoint name `sys_enter`.

After collecting known ids, the test walks all program ids, map ids, and link ids in the system. It filters to the objects it created, reopens each by id, re-queries info, compares it with the saved info, and verifies map contents. A negative program-info query with `nr_map_ids` set but `map_ids == NULL` must fail with `EFAULT`.

## Dependencies

The file depends on `test_progs.h`, the `test_obj_id.bpf.o` object, raw tracepoint attachment, and kernel support for BPF object id enumeration. It also uses environment state such as `env.jit_enabled` and the current uid.

## Integration points

The exported entrypoint is `serial_test_bpf_obj_id()`. It integrates with global kernel BPF id namespaces and validates that objects created through libbpf can be rediscovered through raw BPF UAPI id calls.

## Risks

The global id scans can encounter objects concurrently created or deleted by other tests; the code handles `ENOENT` for objects in a dead row but still depends on finding both created instances. Load-time comparisons allow a 60-second window and could fail on extreme clock issues. JIT assertions depend on `env.jit_enabled` accurately describing kernel state.

## Test/build signals

Build success requires `test_obj_id.bpf.o`. Runtime success is signaled by correct invalid-id failures, valid map/program/link info for both iterations, discovery of exactly two matching program ids, map ids, and link ids, and cleanup of all links and objects.
