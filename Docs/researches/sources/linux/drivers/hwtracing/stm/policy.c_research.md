# Research: sources/linux/drivers/hwtracing/stm/policy.c

## Purpose
This file implements STM master/channel allocation policy management through configfs. Policies map string identifiers to allowed master and channel ranges and optionally include protocol-specific node attributes.

## Important APIs/data structures
Key structures are `struct stp_policy` and `struct stp_policy_node`. Exported helpers include `stp_policy_node_priv()`, `stp_policy_node_get_ranges()`, `to_pdrv_policy_node()`, `get_policy_node_type()`, `stp_policy_unbind()`, `stp_policy_node_lookup()`, `stp_policy_node_put()`, `stp_configfs_init()`, and `stp_configfs_exit()`.

## Control flow
STM core initializes a configfs subsystem named `stp-policy`. Creating a root policy group parses names of the form `<device>[:<protocol>].<policy>`, finds the STM device, looks up the protocol, and binds the device to one policy. Creating child groups allocates policy nodes, initializes protocol-private storage, and sets default ranges to the full STM software master/channel range. Node `masters` and `channels` attributes validate updates against the bound STM device. Lookup walks nested policy node names under the configfs subsystem mutex and returns with the mutex held until `stp_policy_node_put()`.

## Dependencies
The file depends on configfs, STM core device/protocol lookup, STM policy mutexes, protocol-driver private sizes and attributes, and standard allocation helpers.

## Integration points
`core.c` calls `stp_policy_node_lookup()` during char/source output assignment and uses `stp_policy_node_get_ranges()` for channel allocation. Protocols such as `p_sys-t.c` pass extra policy attributes through `get_policy_node_type()`. STM device unregister calls `stp_policy_unbind()`.

## Risks
Policy naming and parsing are ABI-like: device names may contain dots, policy names may not, and protocol is split by the last colon before the final dot. Lookup intentionally returns while holding the configfs subsystem mutex, so callers must always call `stp_policy_node_put()`. A device can have only one active policy, making duplicate policy creation return busy.

## Test/build signals
Runtime signals include `/sys/kernel/config/stp-policy`, successful policy creation for an STM device, valid range updates, rejection of out-of-range masters/channels, protocol-specific attributes for SyS-T policies, and clean unbind on policy or STM device removal.
