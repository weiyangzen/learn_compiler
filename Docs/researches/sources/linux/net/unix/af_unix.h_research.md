# Research: sources/linux/net/unix/af_unix.h

## Purpose
This header shares internal AF_UNIX declarations across the core socket layer, garbage collector, diagnostic module, sysctl support, and BPF sockmap support.

## Important APIs/data structures
- Hash constants `UNIX_HASH_MOD`, `UNIX_HASH_SIZE`, and `UNIX_HASH_BITS` define the per-net AF_UNIX hash table sizing scheme.
- `struct unix_skb_parms` overlays `skb->cb` through `UNIXCB(skb)` and stores sender credentials, optional passed file list, security ID, and consumed-byte count.
- GC declarations cover SCM_RIGHTS graph edge management: `unix_add_edges()`, `unix_del_edges()`, `unix_update_edges()`, `unix_prepare_fpl()`, `unix_destroy_fpl()`, `unix_peek_fpl()`, and `unix_schedule_gc()`.
- Diagnostic helpers `unix_inq_len()` and `unix_outq_len()` are exported for queue-length reporting.
- Sysctl and BPF declarations provide stubs when optional config is disabled.

## Control flow
- The header has no runtime control flow, but its inline stubs determine whether sysctl and BPF support compile out cleanly.
- `UNIXCB(skb)` is used on send, receive, diagnostic, and GC paths to move credentials and file references with skbs.

## Dependencies
- Includes `<linux/uidgid.h>` and references `struct sock`, `struct unix_sock`, `struct scm_fp_list`, `struct sk_psock`, and `struct msghdr` from surrounding kernel headers.
- `CONFIG_SECURITY_NETWORK`, `CONFIG_SYSCTL`, and `CONFIG_BPF_SYSCALL` influence fields and declarations.

## Integration points
- `af_unix.c` is the main consumer for peer lookup, SCM_RIGHTS, diag helpers, sysctl registration, and BPF update hooks.
- `garbage.c` consumes the GC declarations and `UNIXCB(skb).fp` convention.
- `diag.c`, `sysctl_net_unix.c`, and `unix_bpf.c` include this header to avoid exporting broader internals.

## Risks
- `struct unix_skb_parms` must fit inside `struct sk_buff.cb`; `af_unix_init()` has a `BUILD_BUG_ON` for this ABI-sensitive overlay.
- Conditional field `secid` changes the control block layout under security configs, so all users must go through `UNIXCB` helpers consistently.
- Stub declarations must match real function signatures exactly to avoid config-specific build failures.

## Test/build signals
- Build with security networking, sysctl, and BPF enabled/disabled should validate conditional layout and stubs.
- SCM_RIGHTS and credential-passing tests indirectly validate `UNIXCB` field usage.
- Diagnostic module builds validate the exported queue-length declarations.
