# Research: sources/linux/net/netfilter/nf_nat_tftp.c

## Purpose
`nf_nat_tftp.c` provides the NAT callback for the conntrack TFTP helper. TFTP starts on a well-known UDP control flow and then uses related UDP flows, so this module adjusts conntrack expectations to follow the NAT mapping of the master connection.

## Important APIs/Data Structures
- `struct nf_conntrack_nat_helper nat_helper_tftp` registers the NAT helper under the `"tftp"` helper name.
- `help()` is the RCU-published TFTP NAT hook. It receives the triggering packet, conntrack direction metadata, and a prepared `struct nf_conntrack_expect`.
- `exp->saved_proto.udp.port`, `exp->dir`, and `exp->expectfn` are the expectation fields this module mutates before the expectation is registered.
- `nf_nat_follow_master` is assigned as the expectation callback so the related TFTP flow inherits NAT behavior from its master connection.

## Control Flow
At module initialization, `nf_nat_tftp_init()` asserts no hook is already installed, registers the NAT helper, and publishes `help()` through `nf_nat_tftp_hook` with RCU assignment. When the conntrack TFTP helper creates an expectation, `help()` saves the original control-flow source UDP port, marks the expected flow as reply direction, sets the expectation callback to `nf_nat_follow_master`, and registers the related expectation. Registration failure logs a helper message and drops the triggering packet; success accepts it.

On module exit, `nf_nat_tftp_fini()` unregisters the helper, clears the RCU hook pointer, and calls `synchronize_rcu()` so in-flight helper users finish before module memory can disappear.

## Dependencies
The file depends on the conntrack helper and expectation APIs, NAT helper APIs, UDP tuple fields, and the TFTP conntrack header that declares the global hook pointer. It uses RCU for hook publication and module helper registration for netfilter integration.

## Integration Points
- `nf_nat_tftp_hook` connects this NAT module to the TFTP conntrack helper parser.
- `nf_nat_helper_register()` and `nf_nat_helper_unregister()` connect helper lifetime to the netfilter NAT helper registry.
- `nf_ct_expect_related()` publishes the adjusted related-flow expectation to conntrack.
- `nf_nat_follow_master` provides the actual NAT behavior for the eventual related TFTP connection.

## Risks
The hook pointer is global and RCU-protected, so exit ordering must clear it before waiting for a grace period. The module assumes `exp->master` is valid and that the master original source UDP port is the correct saved protocol value for later NAT follow-up. If expectation registration fails, the caller receives `NF_DROP`; this is intentionally conservative but means expectation table exhaustion can drop control packets.

## Test/Build Signals
The module should build when the TFTP conntrack helper and NAT helper support are enabled. Runtime signals are minimal; the main observable failure path is the helper log message "cannot add expectation". Tests should exercise TFTP control packets that create related UDP expectations across NAT, verify `nf_nat_follow_master` is attached, and verify module unload cannot race active RCU hook readers.
