# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/token.c

## Purpose
This file validates BPF token delegation through bpffs mount options, especially from a non-init user namespace. It checks which BPF commands, map types, program types, attach types, libbpf implicit-token paths, LSM hooks, freplace, struct_ops, kallsyms visibility, and token-info reporting are allowed or denied.

## Important APIs/data structures
The main entry point is `serial_test_token()`. `struct bpffs_opts` describes delegated command/map/program/attach masks as numeric masks or strings. Important helpers wrap mount API syscalls (`fsopen`, `fsconfig`, `fsmount`, `fspick`, `move_mount`), pass FDs over Unix sockets (`sendfd()`, `recvfd()`), enter user namespaces (`create_and_enter_userns()`), and manage capabilities (`drop_priv_caps()`, `restore_priv_caps()`). Test callbacks include `userns_map_create()`, `userns_btf_load()`, `userns_prog_load()`, `userns_obj_priv_*()`, `userns_bpf_token_info()`, and `userns_obj_priv_prog_kallsyms()`.

## Control flow
Each subtest builds a `bpffs_opts` policy and calls `subtest_userns()`. That creates a socketpair, forks, and splits into `child()` and `parent()`. The child loads/attaches the `token_lsm` policy, enters a user and mount namespace, creates a bpffs filesystem context, verifies it cannot set delegation options itself, sends the context FD to the parent, waits for the parent to materialize the filesystem with the requested delegation masks, mounts it detached, opens bpffs, creates a BPF token FD, sends that token FD back, then runs the selected callback. The parent receives the fs context, applies delegation masks with `fsconfig`, creates the fs object, signals the child, receives the token FD, waits for child exit, and cleans up.

## Dependencies
Dependencies include Linux new mount API syscalls, user/mount namespace support, bpffs token support, libbpf token-aware object options, capability helpers, sysctl helpers, trace/kallsyms helpers, and generated skeletons for privileged map/program, struct_ops, LSM, kallsyms, and freplace coverage.

## Integration points
The file integrates kernel bpffs delegation with libbpf token behavior. Explicit token tests use `BPF_F_TOKEN_FD` and token FDs. Object-level tests use `bpf_object_open_opts.bpf_token_path`. Implicit-token tests use `/sys/fs/bpf` or `LIBBPF_BPF_TOKEN_PATH`. LSM integration is controlled through BSS fields in `token_lsm`. Kallsyms coverage temporarily adjusts `/proc/sys/kernel/perf_event_paranoid` and `/proc/sys/kernel/kptr_restrict`.

## Risks
The test requires broad privileges in the initial namespace to configure bpffs delegation and sysctls. It manipulates namespaces, mount state, environment variables, and sysctls, so cleanup correctness matters. Kernel or libbpf feature skew can cause failures or unsupported behavior. Some callbacks intentionally expect failures, making error-code specificity important.

## Test/build signals
Passing signals are successful child namespace setup, expected `-EPERM` for unprivileged delegation changes, successful token creation, and per-subtest allow/deny results matching the configured masks. The kallsyms subtest additionally requires sysctl changes and successful symbol discovery for loaded BPF program names.
