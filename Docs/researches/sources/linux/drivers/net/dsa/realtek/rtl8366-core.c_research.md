# Research: sources/linux/drivers/net/dsa/realtek/rtl8366-core.c

## Purpose
This file provides reusable helper logic for RTL8366-style Realtek DSA switch variants. It centralizes VLAN member-configuration allocation, VLAN/PVID updates, VLAN feature enablement, VLAN reset, DSA VLAN add/delete callbacks, and simple ethtool MIB statistics dispatch.

## Important APIs/Data Structures
The helper layer uses `struct realtek_priv` as the device context and delegates chip-specific operations through `priv->ops`. The key data structures are `struct rtl8366_vlan_mc`, `struct rtl8366_vlan_4k`, and `struct rtl8366_mib_counter`, all defined in the shared Realtek header outside this file. Exported APIs include `rtl8366_set_vlan()`, `rtl8366_set_pvid()`, `rtl8366_enable_vlan()`, `rtl8366_enable_vlan4k()`, `rtl8366_reset_vlan()`, `rtl8366_vlan_add()`, `rtl8366_vlan_del()`, and ethtool string/stat helpers.

## Control Flow
VLAN add enables 4K VLAN mode, computes the member and untag masks from bridge VLAN flags, calls `rtl8366_set_vlan()`, and optionally assigns the PVID through `rtl8366_set_pvid()`. `rtl8366_set_vlan()` updates the 4K VLAN table first, obtains or allocates a VLAN member configuration through `rtl8366_obtain_mc()`, then commits the member configuration. `rtl8366_obtain_mc()` searches for an exact VID match, then an empty member configuration, then an unused entry that can be recycled. VLAN delete scans member configurations by VID and removes the target port, clearing an entry when no members remain.

## Dependencies
This helper file depends on chip-specific callbacks in `realtek_ops`: VLAN validity, VLAN MC get/set, 4K VLAN get/set, MC index get/set, VLAN enable toggles, and MIB counter reads. It uses DSA switchdev VLAN objects, bridge VLAN flags, and ethtool string helpers, but performs no direct register access itself.

## Integration Points
Chip drivers such as `rtl8366rb.c` plug these helpers into their `dsa_switch_ops` for `.port_vlan_add`, `.port_vlan_del`, `.get_strings`, `.get_ethtool_stats`, and `.get_sset_count`. The file is also a contract for any RTL8366-like chip driver: a variant must provide a complete `realtek_ops` VLAN backend before these helpers are safe to use.

## Risks
The member-configuration table is small, and recycling unused entries depends on each port's MC index being reported accurately. VLAN add merges members with existing 4K and MC state rather than replacing it, so stale chip state can leak into a new VLAN if reset/init was incomplete. The file comments indicate uncertainty around mandatory 4K VLAN enablement. The ethtool helpers return zero for unsupported string sets in `get_sset_count`, which differs from some drivers that return `-EOPNOTSUPP`.

## Test/Build Signals
Compilation must resolve all exported `REALTEK_DSA` symbols and the chip-specific `realtek_ops` callbacks. Runtime validation should cover adding tagged and untagged VLANs, assigning PVIDs, deleting the last VLAN member, exhausting/recycling member configurations, disabling VLANs through reset, and reading per-port MIB counters through ethtool.
