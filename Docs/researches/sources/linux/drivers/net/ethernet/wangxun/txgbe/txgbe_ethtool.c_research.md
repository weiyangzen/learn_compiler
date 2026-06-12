# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_ethtool.c

## Purpose
`txgbe_ethtool.c` installs TXGBE ethtool operations and implements TXGBE-specific link settings, ring resize, Flow Director rule query/update/delete, Rx ring count reporting, and module EEPROM page reads.

## important APIs/data structures
Public APIs are `txgbe_get_link_ksettings()` and `txgbe_set_ethtool_ops()`. Important local data structures include `struct ethtool_ops`, `struct ethtool_rxnfc`, `struct ethtool_rx_flow_spec`, `struct txgbe_fdir_filter`, `union txgbe_atr_input`, `struct txgbe`, and `struct wx`.

## control flow
Link settings delegate to shared `wx_get_link_ksettings()` and override AML advertised/supported modes from `struct txgbe`. Ring resize mirrors ngbe but cycles `txgbe_down()`/`txgbe_up()`. FDIR get operations walk `fdir_filter_list`; add validates flow type, queue/VF/ring target, location, and mask compatibility, computes the perfect hash, programs hardware when running, and stores the software rule under `fdir_perfect_lock`. Delete removes the software rule and erases hardware if needed. Module EEPROM reads call AML firmware I2C read support.

## Dependencies
Dependencies include Linux PCI, phylink, netdevice APIs, shared libwx ethtool/type/lib helpers, and local `txgbe_type.h`, `txgbe_fdir.h`, `txgbe_aml.h`, `txgbe_ethtool.h`.

## integration points
`txgbe_main.c` calls `txgbe_set_ethtool_ops()` during probe. User space reaches FDIR through `ethtool -N/-n`, ring resizing through `ethtool -G`, link settings through `ethtool`, and module EEPROM through netlink ethtool page requests.

## Risks
Hardware supports one FDIR mask per port, so adding a rule with a different mask fails until all rules are deleted. The source snapshot has a duplicated `struct hlist_node *node2;` declaration in `txgbe_match_ethtool_fdir_entry()`. FDIR rule actions involving VFs depend on `num_vfs` and queue-per-pool state being current.

## test/build signals
Runtime validation includes ethtool link mode output, ring resize while up/down, FDIR rule insert/list/delete, traffic steering/drop behavior, and module EEPROM reads. Build signal is inclusion in `txgbe-objs`.
