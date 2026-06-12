# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/setup.c

## Purpose
This file implements the shared TCP-AO kselftest harness setup layer. It serializes kselftest output across threads, tracks global pass/fail/skip state, creates paired network namespaces connected by a veth, starts optional peer threads with thread-local source/destination addresses, and manages cleanup callbacks. It also provides helpers for temporarily changing `/proc/sys/net/core/optmem_max` for tests that stress TCP-AO per-socket option memory accounting.

## Important APIs/Data Structures
- `__test_msg()`, `__test_ok()`, `__test_fail()`, `__test_xfail()`, `__test_error()`, `__test_skip()` wrap kselftest printing behind `ksft_print_lock`.
- `test_failed()` marks the process as failed; `test_destructor()` runs registered destructors and exits with the correct kselftest status.
- `struct dlist_t` is a small destructor list used by `test_add_destructor()`.
- `open_netns()`, `unshare_open_netns()`, `switch_ns()`, `switch_save_ns()`, and `switch_close_ns()` encapsulate namespace file descriptor handling.
- `synchronize_threads()` is the two-stage barrier used by TCP-AO client/server tests.
- `__thread union tcp_addr this_ip_addr` and `this_ip_dest` expose per-thread local and peer addresses; `test_family` stores the active address family.
- `__test_init()` is the main harness entry called by the `test_init()` macro in `aolib.h`.
- `test_get_optmem()` and `test_set_optmem()` read and write `optmem_max`, restoring the original value through a destructor.

## Control Flow
`__test_init()` installs a SIGINT handler, checks required kernel config symbols, sets the kselftest plan, seeds libc random state, initializes ftrace support, creates parent and child network namespaces, and attaches them with `ktst-veth`. The child namespace is configured first, and an optional peer thread is created with its own `this_ip_addr` and `this_ip_dest`. The parent namespace is then configured and `peer1()` is invoked on the main thread. Peer functions are expected not to return to ordinary control flow; the harness exits pass or fail after peer execution.

The barrier alternates between two slots in `stage_threads[]` so repeated synchronization points do not race with stale waiters. `test_destructor()` runs at process shutdown, invokes all registered cleanup callbacks, and maps the global flags into kselftest exit status.

## Dependencies
The file depends on `aolib.h` for TCP address types, namespace/link helpers, kconfig probes, ftrace setup, kselftest-facing macros, and constants such as `tests_skip_reason`. It includes `kselftest.h` in exactly one translation unit to avoid duplicated static state. Runtime dependencies include network namespaces, veth support, TCP-AO kernel support, `setns(2)`, `unshare(2)`, pthreads, and access to `/proc/sys/net/core/optmem_max`.

## Integration Points
Every TCP-AO C selftest in this group enters through `test_init()` and uses the namespace topology, address globals, and barrier supplied here. The socket helpers in `lib/sock.c` assume `test_family`, `veth_name`, `this_ip_addr`, and `this_ip_dest` have been initialized by this file. Tests that need more socket option memory, especially TCP-AO key limit tests, use `test_set_optmem()` and rely on the registered destructor to revert global sysctl state.

## Risks
`optmem_max` may be global on older kernels, so tests that change it should not run concurrently with other tests that depend on the same sysctl. The peer thread argument is stack allocated in `__test_init()` and is safe only because the peer thread is expected to copy it immediately and the main thread continues into the test; future refactors should avoid introducing delayed reads. The barrier requires all participating threads to hit every synchronization point in the same order. Any early return or skipped barrier in a peer can deadlock the test.

## Test/Build Signals
Successful setup produces a kselftest plan and header, creates two net namespaces and a veth, and then reports per-test results through the wrappers. Skips occur when `NET_NS`, `VETH`, or `TCP_AO` kernel config support is absent. Build signals include pthread, sched, signal, and kselftest header availability plus the TCP-AO local harness declarations from `aolib.h`.
