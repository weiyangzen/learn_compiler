# Research: sources/linux/net/netfilter/xt_devgroup.c

## Purpose
`xt_devgroup.c` implements the `devgroup` xtables match, allowing firewall rules to match packets by the network device group assigned to the input or output interface.

## Important APIs/data structures
The match consumes `struct xt_devgroup_info`, including input/output group values and masks plus flags for inversion. `devgroup_mt()` reads `xt_in(par)` and `xt_out(par)` device group fields. `devgroup_mt_check_hooks()` and `devgroup_mt_checkentry()` validate that rules are placed on hooks where the requested device direction is meaningful.

## Control flow
Rule insertion validates hook compatibility and checks that unknown flags are not set. Packet matching compares the masked group ID of the configured input or output device against the configured group, applying inversion flags for each side.

## Dependencies
The module depends on x_tables, `struct net_device` group metadata, and standard netfilter hook masks.

## Integration points
It registers one `NFPROTO_UNSPEC` match and exposes `ipt_devgroup` and `ip6t_devgroup` aliases. It integrates with routing and device classification workflows where device groups are managed outside iptables.

## Risks
Hook validation is important because input and output devices are not always both available. Device group values are administrative state and may change independently of loaded rules.

## Test/build signals
Build requires network device group support and x_tables. Tests should insert rules for input-only, output-only, and both directions on valid and invalid hooks, verify masks and inversions, and exercise packets with missing input or output device pointers.
