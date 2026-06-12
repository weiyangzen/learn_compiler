# Research: sources/linux/drivers/net/ethernet/microchip/lan743x_ethtool.h

## Purpose

This header defines the LAN743x ethtool register dump ABI and declares the driver's ethtool operations table.

## Important APIs/Data Structures

- `LAN743X_ETH_REG_VERSION` is the ethtool register dump version.
- The first enum defines indexes for common Ethernet CSR dump entries, ending at `MAX_LAN743X_ETH_COMMON_REGS`.
- The second enum defines indexes for optional SGMII register dump entries, ending at `MAX_LAN743X_ETH_SGMII_REGS`.
- `extern const struct ethtool_ops lan743x_ethtool_ops;` exposes the operation table implemented in `lan743x_ethtool.c`.

## Control Flow

This file has no executable control flow. Its enum ordering controls how `lan743x_common_regs()` and `lan743x_sgmii_regs()` populate the ethtool register buffer and how `lan743x_get_regs_len()` sizes that buffer.

## Dependencies

The header includes Linux ethtool definitions. It relies on `lan743x_ethtool.c` to keep register collection in sync with enum indexes and maximum counts.

## Integration Points

- Included by `lan743x_main.c` so probe can assign `netdev->ethtool_ops`.
- Included by `lan743x_ethtool.c` for dump version and register indexes.
- The enum names map to CSR and SGMII MMD registers defined in `lan743x_main.h`.

## Risks

- Adding enum entries requires updating the corresponding dump functions; otherwise ethtool register output can contain zeros or shifted meanings.
- The register dump ABI is order-sensitive, so changing existing enum order can break users that decode dumps.
- SGMII dump length must stay conditional on `adapter->is_sgmii_en` in the implementation.

## Test/Build Signals

Compile signals include both source files seeing the same `lan743x_ethtool_ops` declaration and enum constants. Runtime signals include `ethtool -d` returning `LAN743X_ETH_REG_VERSION`, expected common register count, and an expanded dump when SGMII support is enabled.
