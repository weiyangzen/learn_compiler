# Research: sources/linux/include/uapi/linux/landlock.h

## Purpose
This header defines the Landlock userspace ABI for creating rulesets, adding path or network rules, and restricting the current process with filesystem, TCP port, and IPC-scope constraints.

## Important APIs/data structures
- `struct landlock_ruleset_attr` declares handled filesystem rights, handled network rights, and scoped IPC isolation flags.
- `LANDLOCK_CREATE_RULESET_VERSION` and `LANDLOCK_CREATE_RULESET_ERRATA` are create-ruleset query flags.
- `LANDLOCK_RESTRICT_SELF_*` controls audit logging policy and thread synchronization when applying a ruleset.
- `enum landlock_rule_type` selects `LANDLOCK_RULE_PATH_BENEATH` or `LANDLOCK_RULE_NET_PORT`.
- `struct landlock_path_beneath_attr` is a packed rule containing allowed access bits and an `O_PATH`-style parent fd.
- `struct landlock_net_port_attr` grants TCP bind/connect access for a host-endian port.
- `LANDLOCK_ACCESS_FS_*`, `LANDLOCK_ACCESS_NET_*`, and `LANDLOCK_SCOPE_*` are the access bit namespaces.

## Control flow
Userspace probes the ABI version, creates a ruleset with the access rights it wants Landlock to handle, adds path-beneath and/or TCP-port rules, then calls restrict-self with optional logging and thread-sync flags. After restriction, unhandled rights remain outside this ruleset, handled-but-unallowed rights are denied by default, and nested domains can further reduce access.

## Dependencies
The header depends only on `linux/types.h` for fixed-width UAPI types. The syscalls themselves are declared elsewhere by syscall number headers and libc wrappers.

## Integration points
It integrates with security sandboxes, container runtimes, language runtimes, and service launchers that self-confine without privilege. It also intersects filesystem path resolution, TCP bind/connect, abstract UNIX sockets, signals, audit logging, and `no_new_privs`/thread synchronization.

## Risks
The handled-access model is subtle: rights not listed are not denied, while `LANDLOCK_ACCESS_FS_REFER` has special default-deny history. New ABI versions add rights, so robust programs must probe and only request supported bits. Packed path rule layout and host-endian network port semantics must be preserved. Audit logging flags can hide useful security events if hardcoded incorrectly.

## Test/build signals
Signals include syscall ABI tests for ruleset size growth and zeroed unknown fields, filesystem allow/deny tests for each `LANDLOCK_ACCESS_FS_*` bit, TCP bind/connect tests for port rules, scope tests for abstract UNIX sockets and signals, and ABI-version compatibility tests.
