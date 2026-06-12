# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bind_perm.c

## Purpose

`bind_perm.c` tests cgroup bind permission BPF programs for IPv4 and IPv6. It verifies that privileged low-port binds can be denied or allowed according to BPF program policy even after temporarily disabling `CAP_NET_BIND_SERVICE`.

## Important APIs and Data Structures

The test uses `bind_perm.skel.h`, `test__join_cgroup()`, `bpf_program__attach_cgroup()`, `cap_disable_effective()`, `cap_enable_effective()`, and `try_bind()`. `try_bind()` creates a TCP socket, builds an IPv4 or IPv6 sockaddr, calls `bind()`, and compares `errno` to the expected value.

## Control flow

`test_bind_perm()` unshares into a fresh network namespace, joins a cgroup, opens and loads the skeleton, attaches IPv4 and IPv6 bind programs to the cgroup, disables the effective bind-service capability, and tests port 110 expecting `EACCES` and port 111 expecting success for both families. It restores the capability if it was originally present.

## Dependencies

The file depends on namespace creation, cgroup test helpers, capability helpers, socket APIs, generated skeletons, and cgroup bind hook support in the kernel.

## Integration points

It ties cgroup BPF bind hooks to real socket bind syscalls in an isolated namespace. The test confirms that BPF policy participates in bind permission decisions for both address families.

## Risks

The test needs privileges for network namespace and cgroup operations. It asserts on `errno` after `bind()` and does not inspect bind's return value directly, so errno handling must remain clean. Capability restoration is important for later tests in the same process.

## Test and Build Signals

Passing signals include successful namespace creation, cgroup join, cgroup program attach, capability disable/restore, and expected bind errno values for ports 110 and 111 on IPv4 and IPv6.
