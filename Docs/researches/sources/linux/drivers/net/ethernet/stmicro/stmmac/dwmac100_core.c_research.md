# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac100_core.c

## Purpose
This file implements the stmmac MAC operation table for the older DWMAC100 10/100 Ethernet core. It initializes the MAC, dumps registers, configures MAC address and multicast filtering, handles flow control, provides no-op PMT/IRQ paths for unsupported blocks, and sets up link/MDIO metadata.

## Important APIs/Data Structures
`dwmac100_ops` is the `struct stmmac_ops` table consumed by stmmac. `dwmac100_setup()` fills `mac_device_info` with the register base, 10/100 link capabilities, speed/duplex masks, and MII register field masks. Filtering uses the netdevice multicast/unicast lists and CRC-derived hash bits against `MAC_HASH_HIGH/LOW`.

## Control Flow
Setup prepares `mac_device_info`. Core init sets `MAC_CORE_INIT` and optionally writes VLAN tag registers. `set_filter` handles promiscuous, all-multicast, no-multicast, and hash-filter states, then writes `MAC_CONTROL` and hash registers. Flow control writes pause time and enable bits when duplex is active. Loopback toggles `MAC_CONTROL_OM`.

## Dependencies
The file depends on Linux CRC32, MMIO helpers, stmmac core definitions, and `dwmac100.h`. It calls common `stmmac_set_mac_addr()`, `stmmac_get_mac_addr()`, and `stmmac_set_mac()` from `dwmac_lib.c`.

## Integration Points
The stmmac setup path selects `dwmac100_ops` for DWMAC100 hardware. Netdevice flag changes, multicast list changes, pause configuration, MAC address updates, loopback, and register-dump ethtool paths enter this file through the operation table.

## Risks
DWMAC100 supports only a single perfect MAC address plus hash filtering, so multicast-heavy configurations depend on correct CRC indexing. RX checksum offload and host IRQ status are unsupported and return zero; callers must not infer capability from the presence of callbacks. PMT is intentionally a no-op for this hardware.

## Test/Build Signals
Build signal is successful DWMAC100 stmmac compilation. Runtime signals include 10/100 link operation, MAC address programming, multicast hash behavior, promiscuous/all-multicast transitions, pause frame configuration, loopback toggling, and ethtool register dump values matching DWMAC100 offsets.
