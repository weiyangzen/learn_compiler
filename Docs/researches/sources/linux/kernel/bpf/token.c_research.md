# Research: sources/linux/kernel/bpf/token.c

## Purpose

`token.c` implements BPF token objects. A token is an fd-backed capability delegation object created from a bpffs mount with delegation masks. Later BPF syscalls can use the token to perform namespace-scoped capability checks and to restrict allowed commands, map types, program types, and attach types.

## Important APIs/Data Structures

- `struct bpf_token` holds `refcnt`, owning `userns`, delegation masks (`allowed_cmds`, `allowed_maps`, `allowed_progs`, `allowed_attachs`), and deferred free work.
- `bpf_token_fops` defines token fd release and proc fdinfo display.
- `bpf_token_create()` creates a token fd from `attr->token_create.bpffs_fd`.
- `bpf_token_capable()` checks capability in the token's owning user namespace, falling back to `init_user_ns` when no token is supplied.
- `bpf_token_get_from_fd()`, `bpf_token_inc()`, and `bpf_token_put()` manage fd lookup and lifetime.
- Policy helpers are `bpf_token_allow_cmd()`, `bpf_token_allow_map_type()`, and `bpf_token_allow_prog_type()`.
- LSM hooks include `security_bpf_token_create()`, `security_bpf_token_capable()`, `security_bpf_token_cmd()`, and `security_bpf_token_free()`.

## Control Flow

Token creation validates that the supplied fd is the root of a bpffs superblock, checks path access, requires the caller to be in the same user namespace as that bpffs instance, requires `CAP_BPF` in that namespace, and rejects creation from `init_user_ns`. It then requires at least one bpffs delegation mask to be nonzero, creates an unlinked pseudo inode/file, allocates the token, copies delegation masks from `struct bpf_mount_opts`, passes the token through the LSM create hook, takes a user namespace reference, stores the token in file private data, and publishes the fd.

Capability checks use `bpf_ns_capable()`: requested capabilities are accepted if the caller has that capability in the token user namespace or has `CAP_SYS_ADMIN` there for non-`CAP_SYS_ADMIN` requests. If a token is present, the LSM capability hook must also allow it.

Lifetime is refcounted. `bpf_token_put()` schedules work for the final put, and the worker releases the LSM state, user namespace, and allocation. Fd release drops one reference. Info and fdinfo paths report the delegation masks, printing `any` when the mask covers the known enum range.

## Dependencies

The file depends on bpffs superblock operations and mount options, anonymous/pseudo file creation helpers, user namespace capabilities, path permission checks, fd wrappers, and LSM BPF token hooks. It also depends on enum bounds for BPF commands, map types, program types, and attach types being less than 64 because masks are `u64`.

## Integration Points

`syscall.c` uses tokens for `BPF_MAP_CREATE`, `BPF_PROG_LOAD`, `BPF_BTF_LOAD`, `BPF_BTF_GET_FD_BY_ID`, and `BPF_TOKEN_CREATE` gating. Token fds participate in `BPF_OBJ_GET_INFO_BY_FD` through `bpf_token_fops`. The token object is tied to bpffs mount delegation, making bpffs configuration the administrative integration surface.

## Risks

The security boundary depends on correct user namespace matching and delegation masks. Accidentally allowing token creation in `init_user_ns`, accepting non-root bpffs dentries, or skipping LSM hooks would weaken delegation. Mask width is guarded by `BUILD_BUG_ON()` in fdinfo but policy helpers must continue to reject enum values outside supported ranges. Deferred freeing is required because token release can come from contexts where immediate teardown would be unsafe.

## Test/Build Signals

Runtime tests should cover token creation from a delegated bpffs root, rejection from non-bpffs or non-root paths, same-user-namespace enforcement, `init_user_ns` rejection, mask-limited command/type authorization, fdinfo output, and `BPF_OBJ_GET_INFO_BY_FD` token info. LSM-enabled builds should verify that denied token hooks override namespace capability success.
