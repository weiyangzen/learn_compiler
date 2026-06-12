# Research: sources/linux/drivers/net/bonding/bond_netlink.c

## Purpose

`bond_netlink.c` is the rtnetlink control-plane adapter for the Linux bonding driver. It exposes `kind = "bond"` link creation, mutation, state dump, slave mutation, slave state dump, and bonding-specific extended statistics through `struct rtnl_link_ops bond_link_ops`. It does not implement bonding policy itself; most setters parse netlink attributes and forward them into the shared bonding option layer via `__bond_opt_set()`.

The file is responsible for keeping the netlink ABI aligned with bonding internals: module/device parameters in `struct bond_params`, active slave ifindexes, ARP/IPv6 neighbor-solicitation targets, 802.3ad information, per-slave queue/prio settings, and 802.3ad xstats.

## Important APIs and Data Structures

- `struct rtnl_link_ops bond_link_ops`: exported registration object for rtnetlink. It names the link kind `"bond"`, sets `priv_size = sizeof(struct bonding)`, points `.setup` to `bond_setup`, and wires `.newlink`, `.changelink`, `.fill_info`, `.slave_changelink`, `.fill_slave_info`, and xstats callbacks.
- `bond_policy[]`: validates top-level bond attributes such as `IFLA_BOND_MODE`, `IFLA_BOND_MIIMON`, `IFLA_BOND_ARP_IP_TARGET`, `IFLA_BOND_AD_ACTOR_SYSTEM`, `IFLA_BOND_NS_IP6_TARGET`, `IFLA_BOND_COUPLED_CONTROL`, and `IFLA_BOND_BROADCAST_NEIGH`.
- `bond_slave_policy[]`: validates per-slave mutable attributes: `IFLA_BOND_SLAVE_QUEUE_ID`, `IFLA_BOND_SLAVE_PRIO`, and `IFLA_BOND_SLAVE_ACTOR_PORT_PRIO`.
- `struct bond_opt_value`: local carrier used to pass parsed netlink values into the bonding option layer.
- `bond_get_size()` and `bond_get_slave_size()`: pre-compute netlink dump buffer sizes for master and slave attributes.
- `bond_fill_info()` and `bond_fill_slave_info()`: serialize the current `struct bonding` / `struct slave` state into netlink attributes.
- `bond_get_linkxstats_size()` and `bond_fill_linkxstats()`: expose bonding link xstats, currently meaningful for 802.3ad stats through `bond_3ad_stats_size()` and `bond_3ad_stats_fill()`.

## Control Flow

Creation starts at `bond_newlink()`. The function registers the netdevice, turns carrier off, initializes all bonding delayed works with `bond_work_init_all()`, then applies any supplied bond attributes by calling `bond_changelink()`. If option application fails, it cancels work and unregisters the just-created netdevice.

`bond_changelink()` is a long attribute-to-option dispatcher. For each present `IFLA_BOND_*` attribute it extracts the typed value, initializes a `bond_opt_value`, and calls `__bond_opt_set()` with the corresponding `BOND_OPT_*` id and the original attribute for extack context. Special cases include:

- `IFLA_BOND_ACTIVE_SLAVE` and `IFLA_BOND_PRIMARY` convert ifindex values to device names before passing strings to the option layer.
- `IFLA_BOND_USE_CARRIER` rejects any value other than `1` because disabling carrier use is obsolete.
- `IFLA_BOND_ARP_INTERVAL` rejects simultaneous ARP and MII monitoring when the same request also supplies nonzero `miimon`.
- `IFLA_BOND_ARP_IP_TARGET` clears existing IPv4 targets and iterates nested big-endian IPv4 address attributes.
- `IFLA_BOND_NS_IP6_TARGET` is compiled under IPv6 support, clears existing IPv6 targets, and iterates nested `struct in6_addr` values.
- 802.3ad actor system, priorities, LACP rate, ad select, user port key, coupled control, and neighbor broadcast attributes all go through the same option layer.

`bond_slave_changelink()` follows the same pattern for per-slave netlink changes. Queue id is formatted as `"slave_name:queue_id\n"` because the existing queue-id option parser expects that string shape. Slave priority and 802.3ad actor port priority are passed with `bond_opt_slave_initval()`.

State dumping is the reverse path. `bond_fill_info()` writes mode, active slave ifindex, monitor settings, ARP/NS targets, primary slave ifindex, failover policy, hash policy, peer notifications, 802.3ad parameters, and active 802.3ad aggregator details. Some sensitive 802.3ad actor fields are emitted only when the caller has `CAP_NET_ADMIN`. `bond_fill_slave_info()` writes per-slave link state, failure count, permanent hardware address, queue id, priority, and mode-specific 802.3ad port/aggregator data under RCU.

Initialization and cleanup are intentionally tiny: `bond_netlink_init()` registers `bond_link_ops` with `rtnl_link_register()`, and `bond_netlink_fini()` unregisters it.

## Dependencies

This file depends on core kernel netlink/rtnetlink APIs (`nla_get_*`, `nla_put_*`, `nla_nest_start*`, `rtnl_link_register()`), netdevice lookup and registration APIs, and bonding shared headers from `<net/bonding.h>` and `<net/bond_3ad.h>` through included declarations.

Important local dependencies outside this file include:

- `bond_setup()`, `bond_work_init_all()`, `bond_work_cancel_all()`, and `bond_get_num_tx_queues()` from the main bonding implementation.
- `__bond_opt_set()`, `bond_opt_initval()`, `bond_opt_initstr()`, `bond_opt_initextra()`, `bond_opt_slave_initval()`, and target-clear helpers from the bonding option subsystem.
- `bond_3ad_get_active_agg_info()`, `bond_3ad_stats_size()`, and `bond_3ad_stats_fill()` for 802.3ad information and xstats.
- RCU/rtnl protection assumptions for accessing `bond->primary_slave`, `bond->curr_active_slave`, and per-slave 802.3ad aggregator pointers.

## Integration Points

`bond_link_ops` is consumed by `bonding_init()` in `bond_main.c` through `bond_netlink_init()`. After registration, user space can create and configure bond devices with netlink, and netlink-created devices use the same `bond_setup()` and option paths as module-created or ioctl-configured bonds.

The file is also an ABI boundary for tools such as `ip link add type bond`, `ip link set type bond`, and `ip -d link show`. Per-slave callbacks integrate with rtnetlink slave attributes for devices enslaved under a bond. Extended stats integrate with rtnetlink link xstats using the `LINK_XSTATS_TYPE_BOND` and `BOND_XSTATS_3AD` nests.

## Risks

- The setter path is order-sensitive. For example, `miimon` is stored in a local variable and used to reject a simultaneous ARP interval request, so requests that depend on previous device state rather than same-message attributes rely on option-layer validation.
- The netlink ABI and `bond_policy[]` / fill-size calculations must stay in lockstep. Adding a new `IFLA_BOND_*` attribute without updating policy, size, fill, and changelink paths can produce rejected configuration, truncated dumps, or silent missing state.
- Nested ARP/NS target handling clears existing targets before applying replacements. A failure partway through target parsing can leave a partially changed target set.
- 802.3ad slave dump reads aggregator state under RCU and emits only present aggregator fields; user space must handle missing nested attributes while aggregation is unsettled.
- `IFLA_BOND_AD_ACTOR_SYSTEM` is declared as `NLA_BINARY` with `ETH_ALEN`, but the setter uses `nla_get_u64()` on the attribute payload before passing the value to the option layer. This relies on the option layer's expected representation and is a coupling point to watch when changing actor-system parsing.

## Test and Build Signals

Build coverage comes from compiling the bonding driver with rtnetlink support and relevant optional configs such as IPv6 and 802.3ad support. Important compile-time signals are missing declarations for `bond_link_ops`, `bond_setup()`, option helpers, and `IFLA_BOND_*` enum mismatches.

Runtime test signals should include:

- Creating a bond with netlink and setting mode, `miimon`, `updelay`, `downdelay`, active slave, primary slave, hash policy, peer notification settings, and 802.3ad parameters.
- Verifying invalid address length and invalid Ethernet address rejection in `bond_validate()`.
- Verifying ARP/MII conflict rejection, obsolete `use_carrier = 0` rejection, and IPv4/IPv6 target replacement behavior.
- Dumping `ip -d link show` and checking that master and slave attributes match the configured `struct bonding` and `struct slave` state.
- Exercising 802.3ad xstats dumps for both master and slave contexts.
