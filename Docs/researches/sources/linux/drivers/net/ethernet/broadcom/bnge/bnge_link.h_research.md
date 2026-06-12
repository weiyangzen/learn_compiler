# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_link.h

## Purpose
`bnge_link.h` defines the BNGE link-management interface, firmware constant aliases, cached PHY/link state, cached ethtool-request state, and exported link functions. It is the shared contract between netdev open/service tasks, ethtool operations, and HWRM PHY configuration helpers.

## Important APIs/Data Structures
- `struct bnge_link_info` stores firmware-observed PHY/link state: PHY type/media/address, link status/state, lanes, duplex, pause, autoneg mode, speed masks, forced speed, module status, active FEC/signal mode, cached `PORT_PHY_QCFG` response, and retry state.
- `struct bnge_ethtool_link_info` stores requested ethtool settings: autoneg flags, requested signal mode, duplex, flow control, forced speed, advertising mask, and forced-change marker.
- Constants map HSI values into BNGE names for link state, pause bits, autoneg modes, speed masks, signal modes, and FEC capabilities/enabled states.
- Public functions include PHY probing, link update/reporting, ethtool get/set, common HWRM request fill, module status, support-drop detection, and async event processing.

## Control Flow
The header itself only provides macros and declarations. Runtime control flow uses `BNGE_PHY_CFG_ABLE()` to gate PHY config operations and `BNGE_LINK_IS_UP()` to gate carrier/stat behavior. The structures defined here are read and updated by HWRM query/config code, netdev open/close and timer flows, service task event handling, and ethtool operations.

## Dependencies
- Includes `<linux/ethtool.h>` for ethtool link structures and constants.
- Requires HSI PHY constants from included contexts, typically through `bnge_netdev.h` or HWRM headers.
- Refers to `struct bnge_net`, `struct bnge_dev`, and `struct hwrm_port_phy_cfg_input` from BNGE and HSI headers.

## Integration Points
- Included by `bnge_netdev.h`, making link state available through the main netdev data structures.
- `bnge_hwrm_lib.c` updates `struct bnge_link_info` from `HWRM_PORT_PHY_QCFG` and calls common request-fill helpers.
- `bnge_link.c` implements the exported ethtool and link-state functions.
- `bnge_netdev.c` uses link state for carrier, retry, open/close, service task, and timer logic.

## Risks
- `struct bnge_link_info` mixes firmware-observed state and retry state; callers must know which fields are authoritative after qcaps versus qcfg.
- `struct bnge_ethtool_link_info` stores requested settings that may temporarily differ from firmware state; update paths must rollback on failed set operations.
- FEC and speed aliases are direct HSI constants; HSI changes can silently alter semantics if aliases are not reviewed.
- `BNGE_LINK_IS_UP()` depends on cached state, not a fresh hardware read, so stale link state can affect carrier and stats scheduling until service task refresh.

## Test/Build Signals
- Build verifies that all HSI constants referenced by macros are available.
- Link tests should exercise state transitions through `bnge_link_info` and requested ethtool settings through `bnge_ethtool_link_info`.
- Close/open tests should verify `phy_retry` and `phy_retry_expires` behavior after failed PHY updates.
- Ettool and carrier tests should validate that macros and cached fields stay consistent with firmware qcfg responses.
