# Research: sources/linux/net/bpf/test_run.c

## Purpose
`test_run.c` implements kernel-side execution support for `BPF_PROG_TEST_RUN` across networking and tracing-related BPF program types. It builds temporary skb, XDP, flow dissector, socket lookup, syscall, raw tracepoint, tracing, and netfilter contexts, runs programs repeatedly for timing, copies outputs back to user space, and registers selected test kfuncs used by BPF selftests.

## Important APIs and Data Structures
`struct bpf_test_timer` tracks repeat count and average nanosecond duration while managing RCU/non-migratable execution windows. `bpf_test_timer_enter()`, `bpf_test_timer_leave()`, and `bpf_test_timer_continue()` centralize repeat, signal, and reschedule behavior.

XDP live-frame support uses `struct xdp_page_head` to cache an initialized `xdp_buff` and `xdp_frame` per page, and `struct xdp_test_data` to hold page-pool, RX queue, frame, skb, and batch state.

Shared helpers include `bpf_test_init()` for copying input packet bytes into kernel buffers, `bpf_test_run()` for generic repeated program execution with cgroup storage/run context, `bpf_test_finish()` for returning packet data, retval, and duration, plus `bpf_ctx_init()` and `bpf_ctx_finish()` for optional context user copies.

Public test-run entry points include `bpf_prog_test_run_tracing()`, `bpf_prog_test_run_raw_tp()`, `bpf_prog_test_run_skb()`, `bpf_prog_test_run_xdp()`, `bpf_prog_test_run_flow_dissector()`, `bpf_prog_test_run_sk_lookup()`, `bpf_prog_test_run_syscall()`, and `bpf_prog_test_run_nf()`.

The file also defines exported or BTF-registered selftest kfuncs such as `bpf_fentry_test1()`, `bpf_modify_return_test()`, release/dtor test kfuncs, and BTF ID sets registered at init.

## Control Flow
Most entry points reject unsupported flags, CPU selection, batch size, or data/context combinations first. They then copy user data/context, synthesize the required kernel context, run the program once or repeatedly, and call `bpf_test_finish()` plus context-finish helpers to report results.

`bpf_test_run()` is the common executor for program types that can run directly on a context pointer. It allocates per-program cgroup storage, enters an RCU read-side non-migratable section, installs a BPF run context, disables bottom halves around each run, sets a BPF net context, runs either `bpf_prog_run()` or `bpf_prog_run_xdp()`, and uses the timer helper to repeat or reschedule.

`bpf_prog_test_run_skb()` creates an skb from user bytes, optionally creates non-linear fragments, maps `__sk_buff` fields into real skb state, sets protocol/socket metadata, computes direct packet pointers, executes the program, reconstructs an L2 header if needed, validates checksum-complete mode, converts skb state back to `__sk_buff`, and copies linear/fragments back.

`bpf_prog_test_run_xdp()` builds an `xdp_buff` around packet data and optional `xdp_md`, rejects dev-bound/devmap/cpumap cases, can run either the regular single-buffer path or live-frame batch path, and converts metadata back after execution. Live-frame mode uses a page pool and `xdp_test_run_batch()` to exercise XDP frames and redirect receive handling.

Tracing and raw tracepoint paths run fixed kernel test functions or `bpf_prog_run()` with trace run contexts. Flow dissector, sk_lookup, syscall, and netfilter paths each build their specific minimal kernel context and enforce strict zero/field validation before running the program.

Module initialization registers BTF kfunc ID sets for modify-return and release/dtor selftest kfuncs.

## Dependencies
The file depends on BPF core, verifier-visible BTF IDs, cgroup storage, XDP/page_pool APIs, skb and socket internals, net namespaces, TCP/socket lookup helpers, netfilter hook state, tracepoint definitions, RCU/RCU-trace locking, user-copy APIs, and architecture BPF execution conventions.

Conditional dependencies include IPv6 handling for skb/LWT/netfilter paths and XDP live-frame support through page-pool memory models.

## Integration Points
The BPF syscall path dispatches `BPF_PROG_TEST_RUN` requests to these functions based on program type. BPF selftests rely heavily on this file to run programs without full packet I/O or live kernel hooks.

The test kfuncs integrate with BTF registration so verifier tests can attach fentry/fexit/fmodret programs, exercise kfunc release semantics, and validate destructor metadata.

The skb and XDP paths integrate with networking helpers such as `eth_type_trans()`, `bpf_compute_data_pointers()`, XDP RXQ info, page-pool memory IDs, and `netif_receive_skb_list()`-like receive handling for generated frames.

## Risks
The code intentionally fabricates kernel networking contexts from user input, so validation gaps can expose impossible skb/XDP/netfilter states to BPF programs. Size and zero-range checks in `bpf_ctx_init()`, `verify_user_bpf_flow_keys()`, `verify_and_copy_hook_state()`, skb conversion, and XDP metadata conversion are critical.

Repeat/timing loops hold RCU and manipulate bottom halves; incorrect reschedule handling can create latency or migration bugs. The XDP live-frame path is memory-model sensitive because page-pool ownership, frame scrubbing, redirects, and skb conversion must clean up correctly across batches.

The test functions are ABI-like for selftests. Changing signatures, return values, BTF flags, or registration order can break BPF tests even when production networking behavior is unchanged.

## Test and Build Signals
Build requires `CONFIG_BPF_SYSCALL`; many paths additionally rely on networking, XDP, netfilter, and optional IPv6 configuration. `trace/events/bpf_test_run.h` must generate tracepoints for finish reporting.

Primary validation is the BPF selftest suite, especially tests covering skb test_run, XDP test_run with live frames, flow dissector, sk_lookup, netfilter, raw tracepoint, fentry/fexit/fmodret, kfunc release, checksum-complete mode, non-linear skb input, and invalid context rejection. KASAN, KMSAN, lockdep, and refcount debugging are useful for fabricated packet/context lifetime issues.
