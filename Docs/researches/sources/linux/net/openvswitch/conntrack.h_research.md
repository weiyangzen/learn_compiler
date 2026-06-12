# Research: sources/linux/net/openvswitch/conntrack.h

## Purpose
This header defines the Open vSwitch conntrack interface used by action execution, flow netlink parsing, and datapath namespace lifecycle. It provides real function declarations when conntrack is enabled and safe stubs when it is not.

## Important APIs and Data Structures
- Forward declarations include `struct ovs_conntrack_info`, `struct ovs_ct_limit_info`, and `enum ovs_key_attr`.
- Real APIs under `CONFIG_NF_CONNTRACK` include `ovs_ct_init()`, `ovs_ct_exit()`, `ovs_ct_verify()`, `ovs_ct_copy_action()`, `ovs_ct_action_to_attr()`, `ovs_ct_execute()`, `ovs_ct_clear()`, `ovs_ct_fill_key()`, `ovs_ct_put_key()`, and `ovs_ct_free_action()`.
- `CT_SUPPORTED_MASK` defines the supported OVS CT state bits when conntrack is present and zero otherwise.
- Optional conncount support exports `dp_ct_limit_genl_family`.

## Control Flow
With conntrack enabled, callers invoke the real implementation from `conntrack.c`. Without conntrack, action-copy and execution calls return `-ENOTSUPP`, `ovs_ct_execute()` frees the skb, `ovs_ct_verify()` rejects CT match keys, and `ovs_ct_fill_key()` clears CT fields in the flow key.

## Dependencies
The header depends on `flow.h` for `struct sw_flow_key` and CT key fields. It uses Linux errno/skbuff helpers in the no-conntrack stubs and is included by `datapath.h`, `actions.c`, and flow netlink code.

## Integration Points
This is the compile-time compatibility layer that lets the rest of OVS build across conntrack configurations. `actions.c` can always call `ovs_ct_execute()` and `ovs_ct_clear()`, while the actual behavior depends on configuration. `datapath.c` can always call namespace init/exit wrappers.

## Risks
The no-conntrack `ovs_ct_execute()` stub frees the skb before returning `-ENOTSUPP`, matching action execution ownership expectations but making caller misuse dangerous. Stub signatures must stay exactly aligned with the real functions or feature-matrix builds will fail. `CT_SUPPORTED_MASK` must track UAPI state flags supported by `conntrack.c`.

## Test and Build Signals
The important signal is successful OVS build both with and without `CONFIG_NF_CONNTRACK`. Runtime checks without conntrack should reject CT actions and CT key matches cleanly, while builds with conntrack should expose full CT action and key behavior.
