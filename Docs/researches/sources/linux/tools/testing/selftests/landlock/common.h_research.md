# Research: sources/linux/tools/testing/selftests/landlock/common.h

## Purpose

This header provides shared Landlock selftest utilities for capability management, file descriptor passing, ruleset enforcement, and reusable network/address fixtures. It centralizes helper code that must remain header-local because it relies on kselftest harness metadata and assertion macros.

## Important APIs/Data Structures

- `TEST_F_FORK()` aliases to `TEST_F()` for legacy fixture naming.
- `bin_sandbox_and_launch`, `bin_wait_pipe`, and `bin_wait_pipe_sandbox` name helper executables used by other Landlock tests.
- `_init_caps()`, `disable_caps()`, and `drop_caps()` configure securebits and process capabilities for test isolation.
- `_change_cap()`, `set_cap()`, `clear_cap()`, `set_ambient_cap()`, and `clear_ambient_cap()` manipulate effective, inheritable, and ambient capability state.
- `recv_fd()` and `send_fd()` pass file descriptors over UNIX sockets using `SCM_RIGHTS`.
- `enforce_ruleset()` sets `PR_SET_NO_NEW_PRIVS` and calls `landlock_restrict_self()`.
- `drop_access_rights()` creates and enforces a ruleset from a supplied `landlock_ruleset_attr`.
- `struct protocol_variant` describes socket domain/type/protocol combinations.
- `struct service_fixture` stores network or UNIX socket service endpoints, including IPv4, IPv6, and abstract UNIX address state.
- `set_unix_address()` builds a per-thread abstract UNIX socket name.

## Control Flow

Capability initialization first locks `SECBIT_NOROOT`, fetches the current capability set, clears it, optionally restores a curated permitted capability list, applies the new set, and checks that ambient capabilities are cleared. Individual helpers then adjust effective or inheritable capability bits around test sections that require privilege.

FD passing helpers prepare aligned ancillary data buffers, send or receive one byte plus one file descriptor, and return `-errno` on failure. Ruleset helpers enforce the common Landlock prerequisite of `PR_SET_NO_NEW_PRIVS` before restriction. The socket fixture helper fills abstract UNIX address fields with a name derived from the current thread ID and caller-supplied index.

## Dependencies

The header depends on libcap (`sys/capability.h`), Linux securebits, `prctl`, UNIX sockets, wait/process APIs, networking headers, the kselftest harness, and local Landlock syscall wrappers from `wrappers.h`. Tests including this header must link with libcap, and threaded users may also link with pthreads through the Makefile.

## Integration Points

Most Landlock test files include this header to normalize privilege state and reduce repeated boilerplate. The helper binary name constants are used by exec-oriented tests, while FD passing supports ruleset transfer scenarios. The protocol and service fixtures are shared with network and scoped UNIX socket tests outside this work item.

## Risks

Because capability changes apply to the running test process, incorrect setup can make later assertions misleading or cause cleanup failures. The curated capability list must stay aligned with test needs; missing a capability can cause environment-dependent failures, while adding unnecessary capabilities weakens isolation. Header-local static helpers avoid link conflicts but duplicate code into every including test object.

## Test/Build Signals

Failures usually appear as kselftest assertion failures around `cap_set_proc`, ambient capability checks, `sendmsg`/`recvmsg`, or `landlock_restrict_self()`. Build signals include needing libcap symbols and local `wrappers.h` syscall wrappers. Successful consumers use these helpers without producing standalone output because this header is not a test binary by itself.
