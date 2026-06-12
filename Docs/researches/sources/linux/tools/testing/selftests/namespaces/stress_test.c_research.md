# Research: sources/linux/tools/testing/selftests/namespaces/stress_test.c

## Purpose
This file stress-tests namespace active-reference accounting and `listns()` behavior under high churn. It repeatedly creates, lists, paginates, and destroys namespaces to catch leaks, duplicate pagination entries, and concurrency bugs.

## Important APIs/Data Structures
The central request object is `struct ns_id_req`, usually queried through `sys_listns()`. Namespace IDs are stored in fixed `__u64` arrays sized for stress batches. The suite uses `setup_userns()`, `get_userns_fd()`, `setns()`, `unshare()` for net/uts/ipc namespaces, forked workers, socketpairs for child readiness, and wait/kill cleanup paths.

## Control Flow
The tests establish a baseline `listns()` count, create many namespaces either sequentially or concurrently, then assert counts return to baseline after all children exit. Specific scenarios include 100 rapid user namespace cycles, 50 concurrent user namespaces, mixed namespace type creation, nested user namespace hierarchies, pagination with five-ID batches and duplicate checks, 20 worker processes doing concurrent create/list loops, and batch churn that mimics repeated container startup/shutdown.

## Dependencies
The file depends on `listns()` availability, user namespace setup helpers, namespace creation permissions, process forking, socketpairs, and kselftest assertions. Mixed and churn tests require permission to create network, UTS, and IPC namespaces after entering a user namespace.

## Integration Points
This is the load-oriented companion to the functional and permission `listns()` tests. It validates that active-reference counts converge back to baseline and that pagination remains stable under a larger namespace population.

## Risks
The tests assume the host does not have unrelated namespace churn that changes baseline counts during execution. Large process counts can be affected by resource limits. If a child setup path fails, parent cleanup kills remaining children and fails the test to avoid leaking processes.

## Test/Build Signals
Passing stress runs return to the original `listns()` count after each scenario and find no duplicate IDs during pagination. `ENOSYS` from `listns()` is a skip. Count mismatches after cleanup are strong leak or active-reference regression signals.
