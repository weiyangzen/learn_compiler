# Research: sources/linux/security/smack/smack_netfilter.c

## Purpose

`smack_netfilter.c` provides Smack's optional netfilter integration. Its job is narrow: for locally generated IPv4 and, when enabled, IPv6 packets, it copies the socket's outbound Smack secid into `skb->secmark` so downstream networking and packet receive logic can identify the Smack label through the kernel secmark mechanism.

## Important APIs and Data Structures

- `smack_ip_output()` is the netfilter hook callback. It obtains the full socket with `skb_to_full_sk()`, reads the socket's `struct socket_smack`, and writes `ssp->smk_out->smk_secid` to `skb->secmark`.
- `smack_nf_ops[]` defines the registered hooks:
  - IPv4 `NFPROTO_IPV4`, `NF_INET_LOCAL_OUT`, `NF_IP_PRI_SELINUX_FIRST`.
  - IPv6 `NFPROTO_IPV6`, `NF_INET_LOCAL_OUT`, `NF_IP6_PRI_SELINUX_FIRST` when `CONFIG_IPV6` is enabled.
- `smack_net_ops` is a `struct pernet_operations` binding network namespace init/exit to hook registration.
- `smack_nf_ip_init()` is called from Smack's late init path and registers `smack_net_ops` only if `smack_enabled` is nonzero.

## Control Flow

During Smack device init, `smack_lsm.c` calls `smack_nf_ip_init()`. If Smack was not selected at boot, initialization returns without registering anything. Otherwise, `register_pernet_subsys()` installs `smack_nf_register()` for each network namespace. Namespace registration calls `nf_register_net_hooks()` with `smack_nf_ops`, and namespace teardown calls `nf_unregister_net_hooks()`.

For each local output packet passing through the hook, `smack_ip_output()` looks up the associated socket. If a socket is available, it derives the socket security blob, reads the outbound label `smk_out`, writes its secid into `skb->secmark`, and accepts the packet. Packets without a full socket are accepted unchanged.

## Dependencies

- Linux netfilter core for hook registration and lifecycle.
- IPv4 and optional IPv6 netfilter constants.
- Network namespace pernet operations.
- Smack socket blob helpers and labels from `smack.h`.
- `smack_enabled`, which is set by the main Smack LSM initialization in `smack_lsm.c`.

## Integration Points

- Called by `smack_initcall()` after main LSM setup.
- Supplies secmarks later consumed by Smack packet-label helpers in `smack_lsm.c`, especially `smack_from_skb()` when `CONFIG_NETWORK_SECMARK` is active.
- Shares the outbound socket label `smk_out` assigned and updated by Smack socket hooks and xattr/setsecurity paths.
- Uses netfilter priorities named after SELinux constants, placing the hook early in local output relative to other security secmark users.

## Risks

- The hook trusts that a non-NULL full socket has a valid Smack socket blob and outbound label.
- Packets not associated with a full socket receive no secmark here and must fall back to NetLabel or ambient labeling elsewhere.
- Hook priority interactions matter when other netfilter users set or consume `skb->secmark`.
- Because registration is per network namespace, failures from `register_pernet_subsys()` can disable this secmark propagation globally.

## Test and Build Signals

- Build coverage requires `CONFIG_SECURITY_SMACK_NETFILTER` or equivalent Smack build wiring and should be checked with IPv6 both enabled and disabled.
- Runtime boot logs should include `Smack: Registering netfilter hooks` when Smack is enabled and netfilter support is configured.
- Packet tests should verify locally generated IPv4 packets get `skb->secmark` from `smk_out`; IPv6 should do the same when compiled in.
- Negative-path tests should confirm no registration occurs when Smack is not enabled and that packets without sockets continue with `NF_ACCEPT`.
