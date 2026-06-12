# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.h

## Purpose
`bnxt_ethtool.h` declares the ethtool-facing interface for the bnxt driver. It exposes the `bnxt_ethtool_ops` table, firmware/NVM helper entry points, link-mode conversion helpers, and LED/reset constants used by the ethtool implementation and companion driver modules.

## Important APIs/Data Structures
- `struct bnxt_led_cfg` is the packed per-LED configuration payload used by physical-id LED programming.
- `BNXT_LED_DFLT_ENA`, `BNXT_LED_DFLT_ENA_SHIFT`, and `BNXT_LED_DFLT_ENABLES(x)` encode repeated LED enable fields for HWRM LED requests.
- `BNXT_FW_RESET_AP` and `BNXT_FW_RESET_CHIP` translate ethtool reset classes into the driver-supported shared reset bitmasks.
- `BNXT_PXP_REG_LEN` defines the register dump size used by ethtool register access.
- `BNXT_IP_PROTO_FULL_MASK` and `BNXT_IP_PROTO_WILDCARD` are shared classifier constants for ntuple IP protocol masks.
- The declared functions cover RSS indirection size, firmware speed conversion, NVM device info, firmware reset, package flashing, package version lookup, ethtool init/free, NVRAM item lookup, NVRAM writes, and NVRAM reads.

## Control Flow
- This header has no standalone runtime control flow. It shapes control flow by allowing other bnxt modules to call ethtool/NVM helpers implemented in `bnxt_ethtool.c`.
- The LED macros are expanded by callers to populate the enable bitmap before issuing firmware LED configuration commands.
- Reset macros are used by the reset callback to match userspace ethtool reset flags to firmware reset operations.

## Dependencies
- The constants depend on firmware HSI macros such as `PORT_LED_CFG_REQ_ENABLES_*`.
- Function declarations depend on kernel `struct net_device`, `struct firmware`, and `struct netlink_ext_ack` types, plus HWRM NVM output structures.
- The header assumes driver-private `struct bnxt` is visible to including sources through local include order.

## Integration Points
- Included by bnxt files that need package flashing, NVM access, ethtool initialization, or link-speed conversion.
- `bnxt_ethtool_ops` is assigned to the netdevice ethtool operation pointer by the main driver.
- Devlink or firmware-management paths can call the declared package/NVM helpers without depending on static callbacks inside `bnxt_ethtool.c`.

## Risks
- The header currently declares `bnxt_find_nvram_item` twice with the same prototype, which is harmless for C compilation but creates maintenance noise.
- LED enable bit shifts must remain aligned with firmware field layout; adding LED fields without updating the macro pattern can configure the wrong LED.
- Reset bitmask definitions expose only supported reset classes; mismatches with ethtool reset semantics can cause unsupported reset requests to be accepted or rejected incorrectly.

## Test/Build Signals
- Compile signals include prototype consistency between this header and `bnxt_ethtool.c`.
- Runtime signals come indirectly from successful ethtool reset, register dump, LED identify, firmware update, and NVRAM read/write operations.
