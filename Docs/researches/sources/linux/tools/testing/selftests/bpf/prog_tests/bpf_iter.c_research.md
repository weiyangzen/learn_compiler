# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_iter.c

## Purpose

This file is a broad BPF iterator selftest driver. It exercises iterator attachment, iterator file creation, pinned iterator links, task-scoped iterator link info, map element iterators, socket local storage iterators, task VMA iteration, kernel symbol iteration, and negative verifier cases around iterator output buffers. The main entrypoint, `test_bpf_iter()`, registers many subtests that validate both successful iterator reads and expected attach/load failures.

## Important APIs/data structures

- Libbpf skeletons: the file includes many generated skeletons such as `bpf_iter_tasks`, `bpf_iter_bpf_hash_map`, `bpf_iter_bpf_sk_storage_map`, `bpf_iter_task_vmas`, `bpf_iter_vma_offset`, and protocol iterators for TCP, UDP, UNIX sockets, links, and ksyms.
- Iterator APIs: `bpf_program__attach_iter()`, `bpf_iter_create()`, `bpf_link__pin()`, `bpf_link__update_program()`, `bpf_link_get_info_by_fd()`, and `union bpf_iter_link_info`.
- Map APIs: `bpf_map_create()`, `bpf_map_update_elem()`, `bpf_map_lookup_elem()`, `bpf_map_get_info_by_fd()`, and `bpf_map__fd()`.
- Task and process helpers: `sys_gettid()`, `sys_pidfd_open()`, `pthread_create()`, `fork()`, `waitpid()`, `/proc/<pid>/maps`, and `get_uprobe_offset()`.
- Shared helpers: `do_dummy_read_opts()`, `do_read_map_iter_fd()`, `read_fd_into_buffer()`, and `check_bpf_link_info()` centralize iterator lifecycle and common assertions.

## Control flow

`test_bpf_iter()` initializes a mutex and conditionally runs named subtests through `test__start_subtest()`. Simple iterator tests open/load a skeleton, attach one iterator program, create an iterator fd, drain it with `read()`, and destroy the skeleton. Task tests build `bpf_iter_attach_opts` with `linfo.task.tid`, `pid`, or `pid_fd`, then compare BPF-side counters for known and unknown task ids.

Map iterator tests populate maps, attach an iterator to a specific map fd through `linfo.map.map_fd`, read the iterator output, and compare BPF-side sums or modified map state. `do_read_map_iter_fd()` deliberately destroys the link and skeleton before reading to verify iterator fd lifetime keeps the needed map state alive. Socket storage tests add storage to sockets, iterate to delete or mutate it, then verify userspace map lookups.

The file iterator path pins an iterator link at `/sys/fs/bpf/bpf_iter_test1`, reads expected output, updates the pinned link to another program, and reads changed output. Overflow tests tune BPF rodata to fill seq_file buffers and validate restart, `E2BIG`, and `ret 1` behavior. Task VMA tests compare iterator output with `/proc/<pid>/maps`; the dead-task test repeatedly creates and reads iterators while short-lived child processes exit. VMA offset tests locate the offset of `trigger_func()` through iterator output and compare it to `get_uprobe_offset()`.

## Dependencies

The file depends on `test_progs.h`, `task_local_storage_helpers.h`, pthreads, process syscalls, and all included BPF skeleton headers. It assumes bpffs is available for pinned iterator testing, the kernel supports the iterator targets under test, and network/socket/task iterator infrastructure is enabled. Some cases require working pidfd, task VMA, ksym, socket storage, and map iterator support.

## Integration points

This test integrates with the BPF selftest harness by exporting `test_bpf_iter()` and an additional `test_bpf_sockmap_map_iter_fd()` helper-style test function. It uses BPF-side `.bss`, `.data`, and `.rodata` fields from skeletons as the assertion boundary between userspace and BPF programs. It also validates kernel UAPI contracts for iterator link info, pinned links, map iterator attach options, and seq_file read behavior.

## Risks

The test is sensitive to kernel feature availability, process/thread counts, RCU timing, and bpffs state. Task iterator counts can shift if the harness creates additional threads. The dead-task VMA loop is timing-dependent. Several cleanup paths close fds and destroy links manually; missing cleanup could leave pinned bpffs paths or open sockets. The overflow logic depends on the seq_file buffer size being eight pages, so kernel changes to iterator buffering could require expectation updates.

## Test/build signals

Successful build requires all referenced skeletons to be generated from their BPF sources. Runtime success is signaled by all `test__start_subtest()` cases passing their `ASSERT_*` checks. Important signals include successful iterator reads ending with nonnegative lengths, expected attach/load failures for invalid iterator programs, correct map value sums and mutations, matching `/proc/<pid>/maps` output, expected `E2BIG` on overflow, and correct BPF link info for task-scoped iterators.
