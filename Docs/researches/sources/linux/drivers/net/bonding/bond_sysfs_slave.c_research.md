# Research: sources/linux/drivers/net/bonding/bond_sysfs_slave.c

## Purpose
This file provides read-only sysfs attributes attached to each bonding slave kobject. It exposes per-slave state that is narrower than the per-bond sysfs group and focused on the attached interface.

## Important APIs/data structures
The local `struct slave_attribute` wraps `struct attribute` and a `show(struct slave *, char *)` callback. `SLAVE_ATTR_RO()` declares read-only attributes for `state`, `mii_status`, `link_failure_count`, `perm_hwaddr`, `queue_id`, `ad_aggregator_id`, `ad_actor_oper_port_state`, and `ad_partner_oper_port_state`.

The exported integration points are `slave_sysfs_ops`, `bond_sysfs_slave_add()`, and `bond_sysfs_slave_del()`.

## Control flow
When a slave sysfs file is read, `slave_show()` converts the kobject to `struct slave`, converts the attribute to `struct slave_attribute`, and calls the attribute-specific show function. Ordinary fields are formatted directly. 802.3ad fields return numeric LACP/aggregator state only when the bond is in `BOND_MODE_8023AD` and the slave currently has an aggregator; otherwise they return `N/A`.

## Dependencies
The file depends on the bonding core's slave kobject representation, `to_slave()`, `bond_slave_state()`, `bond_slave_link_status()`, `SLAVE_AD_INFO()`, RCU access to the aggregator pointer, and sysfs helpers.

## Integration points
Slave attach code calls `bond_sysfs_slave_add()` after the slave kobject exists, and release/teardown calls `bond_sysfs_slave_del()`. These attributes complement the aggregate per-bond `queue_id` and procfs slave output.

## Risks
The attributes are read-only but can observe state concurrently with link changes and LACP changes. Aggregator access uses RCU for `ad_aggregator_id`; the actor/partner state helpers use `rcu_access_pointer()` only as an existence check, so callers rely on broader slave lifetime guarantees. Formatting is user ABI and should remain stable.

## Test/build signals
Build signals are successful bonding builds with 802.3ad structures available. Runtime signals include enslaving/releasing devices, reading the slave sysfs files in non-802.3ad and 802.3ad modes, changing queue ids, inducing link failures, and confirming files disappear on slave removal.
