# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/uprobe_multi_test.c

## Purpose
This file is the main userspace test harness for multi-uprobe functionality. It covers skeleton autoattach, pattern/symbol attach APIs, raw link creation, PID filtering for processes and clone-VM tasks, USDT attachment, attach failure validation, consumer attach/detach combinations, session probes, cookies, recursion, verifier tests, and attach/detach benchmarks.

## Important APIs/data structures
The entry point is `test_uprobe_multi_test()`. Important local trigger functions are `uprobe_multi_func_1()`, `_2()`, `_3()`, `usdt_trigger()`, and `uprobe_session_recursive()`. `struct child` manages forked, cloned, or pthread trigger contexts. The file uses generated skeletons for `uprobe_multi`, bench, USDT, consumers, PID filter, session variants, and verifier coverage. Key APIs include `bpf_program__attach_uprobe_multi()`, `bpf_program__attach_usdt()`, raw `bpf_link_create(BPF_TRACE_UPROBE_MULTI)`, `elf_resolve_syms_offsets()`, `clone()`, `fork()`, and pthreads.

## Control flow
The harness can trigger probes in-process or in a child process/thread. `uprobe_multi_test_run()` seeds BSS with expected function addresses, PID filters, and user pointers, triggers functions, optionally kicks a child, then checks entry, return, sleepable, PID, TID, and USDT counters. `test_skel_api()` uses skeleton autoattach. `test_attach_api_*()` attaches by wildcard pattern or explicit symbols, with and without PID filters. `test_link_api()` uses raw link creation. Failure tests validate bad counts, bad pointers, invalid paths, invalid flags/PIDs, trap-instruction attach, and incompatible ref-counter offsets. `test_consumers()` spawns 16 threads to test all before/after combinations of entry, return, and session consumers on one function. PID-filter tests attach separate programs to multiple child tasks. Session tests validate session counts, single-function consumers, cookies, and recursive cookie return order. Bench tests attach to helper binary `./uprobe_multi` and expect 50,000 hits.

## Dependencies
Dependencies include generated skeletons, libbpf internal symbol resolution helpers, local SDT/USDT macros, pthreads, clone/fork/wait, helper binary `./uprobe_multi`, raw BPF link APIs, and architecture-specific trap behavior for the x86_64 failure case.

## Integration points
The file integrates the high-level libbpf multi-uprobe attach API, low-level `bpf_link_create` UAPI, USDT helpers, PID filtering, session semantics, and verifier subtests. It is also a benchmark entry point for attach/detach performance and high-count probe triggering.

## Risks
This is concurrency-heavy and uses processes, threads, and clone-VM tasks; cleanup must release pipes, threads, links, and children. Benchmarks depend on the helper binary and can be slower than normal correctness subtests. Failure expectations are tied to exact kernel error codes. The consumer matrix is complex and can expose race-sensitive behavior in attach/detach transitions.

## Test/build signals
Pass requires expected counters for all attach modes, expected raw-link success/failure codes, no bad PID observations, correct session/cookie recursion values, 50,000 benchmark hits for uprobe and USDT helpers, and success from `RUN_TESTS(uprobe_multi_verifier)`.
