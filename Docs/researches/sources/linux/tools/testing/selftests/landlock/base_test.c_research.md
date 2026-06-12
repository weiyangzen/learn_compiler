# Research: sources/linux/tools/testing/selftests/landlock/base_test.c

## Purpose

This Landlock selftest covers core userspace ABI behavior for ruleset creation, rule addition, self-restriction, ruleset file descriptors, credential transfer, and reported Landlock ABI/errata flags. It focuses on syscall argument validation, errno ordering, and basic enforcement semantics.

## Important APIs/Data Structures

- `struct landlock_ruleset_attr` declares handled access rights or scoped restrictions for new rulesets.
- `struct landlock_path_beneath_attr` describes path-beneath rules and their allowed access masks.
- `landlock_create_ruleset()`, `landlock_add_rule()`, and `landlock_restrict_self()` are the main Landlock syscalls under test.
- `LANDLOCK_CREATE_RULESET_VERSION` and `LANDLOCK_CREATE_RULESET_ERRATA` query ABI information.
- Restrict flags include `LANDLOCK_RESTRICT_SELF_TSYNC` and audit logging flags.
- Helpers from `common.h` provide `drop_caps()`, `send_fd()`, and `recv_fd()`.
- Keyring syscalls `KEYCTL_JOIN_SESSION_KEYRING` and `KEYCTL_SESSION_TO_PARENT` exercise credential-transfer paths.

## Control Flow

`inconsistent_attr` allocates a page-sized buffer and probes `landlock_create_ruleset()` with invalid sizes, null pointers, oversized input, minimal valid sizes, and nonzero tail data to verify copy and size validation. `abi_version` checks that version query returns ABI 9 and that invalid argument combinations fail. `errata` queries the errata bitmask and validates incompatible flag combinations.

`create_ruleset_checks_ordering`, `add_rule_checks_ordering`, and `restrict_self_checks_ordering` verify that invalid flags, bad file descriptors, bad rule types, bad user pointers, permission checks, and valid calls fail or pass in the intended order. The restrict-self ordering test also checks that unprivileged enforcement requires `PR_SET_NO_NEW_PRIVS`.

`restrict_self_fd`, `restrict_self_fd_logging_flags`, and `restrict_self_logging_flags` validate file descriptor and logging-flag combinations, including the special accepted `ruleset_fd = -1` path for `LANDLOCK_RESTRICT_SELF_LOG_SUBDOMAINS_OFF`.

`ruleset_fd_io` confirms Landlock ruleset FDs reject read and write operations with `EINVAL`. `ruleset_fd_transfer` sends a ruleset FD over a UNIX socket, has a child enforce it, and proves the child is restricted while the parent remains unrestricted. `cred_transfer` verifies Landlock credentials survive a keyring-based `KEYCTL_SESSION_TO_PARENT` credential transfer path.

## Dependencies

The file depends on Linux Landlock and keyctl UAPI headers, `prctl`, file descriptor operations, UNIX sockets, process creation/waiting, and the local `common.h` helper set. It uses `/tmp`, `/`, and `/dev/null` as stable filesystem targets for path and FD checks.

## Integration Points

This is a foundational Landlock selftest integrated into the kselftest harness through `TEST()` macros and `TEST_HARNESS_MAIN`. It validates kernel syscall ABI contracts that other Landlock tests assume: ABI version, flag validation, ruleset FD behavior, enforcement prerequisites, cross-process FD transfer, and credential propagation.

## Risks

The test hard-codes ABI version `9`; it must be updated when the expected Landlock ABI changes. Errno ordering assertions are intentionally strict, so kernel-side validation reorderings can fail tests even if user-visible functionality still mostly works. Some checks depend on permissions and environment state, especially capability dropping, `/tmp` availability, keyring behavior, and `PR_SET_NO_NEW_PRIVS`.

## Test/Build Signals

Pass signals are exact errno matches and successful enforcement in the valid paths. Failures identify regressions in syscall validation order, accepted flag combinations, FD semantics, or credential preservation. The test builds as a Landlock `*_test.c` program and links against libcap through the directory Makefile because `common.h` manipulates process capabilities.
