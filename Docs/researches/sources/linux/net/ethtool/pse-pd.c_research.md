# Research: sources/linux/net/ethtool/pse-pd.c

## Purpose
Implements the ethtool netlink interface for Ethernet PSE/PD power control and status. It exposes PSE GET/SET operations for PoDL and IEEE 802.3 Clause 33 controls, power limits, priority, and asynchronous PSE notifications.

## Important APIs/Data Structures
- `struct pse_req_info` wraps `ethnl_req_info`; `struct pse_reply_data` stores `ethtool_pse_control_status`.
- `ethnl_pse_get_policy` and `ethnl_pse_set_policy` define accepted netlink attributes, including PHY-qualified headers, admin controls, power limit, and priority.
- `ethnl_pse_request_ops` registers request command, reply command, sizing/fill callbacks, cleanup, and set handler.
- External PSE core calls include `pse_ethtool_get_status()`, `pse_ethtool_set_prio()`, `pse_ethtool_set_pw_limit()`, `pse_ethtool_set_config()`, `pse_has_podl()`, and `pse_has_c33()`.

## Control Flow
GET starts in `pse_prepare_data()`, enters ethtool ops with `ethnl_ops_begin()`, resolves a PHY through `ethnl_req_get_phydev()`, validates `phydev->psec`, and fills `data->status` from the PSE core. `pse_reply_size()` mirrors the optional status fields so `pse_fill_reply()` can emit only populated attributes, including nested Clause 33 power-limit ranges. `pse_cleanup_data()` releases `c33_pw_limit_ranges`.

SET resolves the PHY, validates PSE presence and capability for requested PoDL/C33 controls, applies priority and power limit first, then builds a `pse_control_config` for admin-control updates. The function returns zero or an errno because no normal set notification is configured.

`ethnl_pse_send_ntf()` builds and multicasts `ETHTOOL_MSG_PSE_NTF` with a `_PSE_NTF_EVENTS` bitmask and is exported for PSE providers.

## Dependencies
- Etthool netlink helpers from `common.h` and `netlink.h`.
- PHY selection and `struct phy_device` from phylib.
- PSE provider API from `linux/pse-pd/pse.h`.
- Generic netlink attribute construction and multicast helpers.

## Integration Points
- Registered through `ethnl_pse_request_ops` for ethtool netlink dispatch.
- Uses PHY-scoped ethtool headers, so multi-PHY devices can target a specific PHY.
- PSE drivers feed status/configuration through the PSE core and can call `ethnl_pse_send_ntf()` under RTNL.

## Risks
- Error path in `pse_prepare_data()` returns after `ethnl_req_get_phydev()` failure without calling `ethnl_ops_complete()`, so callers must rely on helper semantics or this can leave ops state unbalanced.
- Optional-field encoding depends on `> 0` sentinel semantics; valid zero-valued states cannot be represented as present.
- Power-limit range sizing and fill logic must remain aligned with status allocation and cleanup.

## Test/Build Signals
- Built as part of the ethtool netlink object set when PSE support is enabled in the surrounding kernel config.
- Runtime validation signals include extack messages for missing PHY, missing PSE, and unsupported PoDL/C33 controls.
- No local KUnit test is present in this listed file.
