# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_xsk.h

## Purpose
This header defines the shared contract for the AF_XDP test application implemented in `test_xsk.c`. It centralizes constants, helper inlines, data structures, scenario prototypes, and the ordered test tables used by the XSK selftest harness.

## Important APIs/data structures
Important constants include result codes `TEST_PASS`, `TEST_FAILURE`, `TEST_CONTINUE`, `TEST_SKIP`, packet/UMEM sizes, sysfs/procfs paths, and socket busy-poll option fallbacks. `enum test_mode` distinguishes SKB, driver, zero-copy, and all-mode execution. `struct xsk_socket_info` stores RX/TX rings, socket handle, UMEM pointer, packet stream, batch sizes, MACs, and TX validation flags. `struct xsk_umem_info` stores fill/completion rings, UMEM handle, backing buffer, frame sizing, ring sizes, base address, and unaligned-mode state. `struct ifobject` represents one network endpoint and its XDP/XSK capabilities. `struct pkt_stream` and `struct pkt` describe expected packet sequences. `struct test_spec` is the mutable per-scenario plan.

## Control flow
The header does not execute tests directly. It shapes control flow by declaring `test_init()`, interface lifecycle helpers, UMEM/socket configuration helpers, packet stream helpers, worker functions, and all `testapp_*()` scenario functions. The static `tests[]` array lists normal scenarios, while `ci_skip_tests[]` lists flaky, hugepage-dependent, hardware-dependent, or long-running scenarios that CI can omit.

## Dependencies
It includes Linux ethtool and XDP UAPI headers, `../kselftest.h`, and local `xsk.h`. It assumes definitions such as `MAX_SOCKETS`, `struct xsk_xdp_progs`, and libxsk ring/socket types are available through those includes.

## Integration points
This file is the integration surface between the selftest runner and `test_xsk.c`: callers select entries from `tests[]` or `ci_skip_tests[]`, initialize a `test_spec`, and run the referenced function pointer. It also exposes worker functions for pthread execution and packet stream management for test setup/cleanup.

## Risks
Because the test arrays are static in the header, including this header in multiple C files would duplicate table definitions. Struct fields encode shared mutable state across worker threads, so layout changes must be coordinated with `test_xsk.c`. Constants such as socket option numbers and sysfs paths depend on kernel ABI behavior.

## Test/build signals
Build success requires all declared `testapp_*()` functions to be implemented by `test_xsk.c` and the local XSK headers to provide the referenced ring/socket types. Runtime signals are the scenario names in `tests[]` and `ci_skip_tests[]`, which determine which AF_XDP cases are exercised or skipped.
