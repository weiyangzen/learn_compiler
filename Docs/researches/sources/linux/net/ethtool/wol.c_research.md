# Research: sources/linux/net/ethtool/wol.c

## Purpose
Implements ethtool netlink GET/SET for Wake-on-LAN modes and SecureOn password handling.

## Important APIs/Data Structures
- `struct wol_reply_data` contains `ethtool_wolinfo` and `show_sopass`.
- `ethnl_wol_get_policy` and `ethnl_wol_set_policy` validate request attributes.
- `ethnl_wol_request_ops` registers GET, SET, and `ETHTOOL_MSG_WOL_NTF` notification behavior.

## Control Flow
GET requires driver `get_wol`, calls it under ethtool ops protection, and suppresses SecureOn password in notifications by checking `genl_info_is_ntf()`. Reply sizing/filling emits supported/current modes as a bitset and conditionally includes `sopass`.

SET requires both `get_wol` and `set_wol`, reads current WOL state, applies mode bitset updates, rejects unsupported enabled modes, validates SecureOn password support, updates password bytes when supplied, skips no-op changes, calls `set_wol()`, and caches `dev->ethtool->wol_enabled`.

## Dependencies
- Bitset helpers from `bitset.h`.
- Driver callbacks `get_wol` and `set_wol`.
- WOL string table `wol_mode_names`.
- `WAKE_MAGICSECURE` and `SOPASS_MAX` ethtool definitions.

## Integration Points
- Normal ethtool netlink request handling via `ethnl_wol_request_ops`.
- Notification payload excludes the SecureOn password to avoid leaking secret material.
- Device power-management state can consult `dev->ethtool->wol_enabled`.

## Risks
- Password is returned for non-notification GETs when supported; callers must protect access appropriately.
- Drivers must keep `supported` and `wolopts` coherent because this layer enforces unsupported-mode rejection.
- No explicit ethtool ops begin/complete is used in SET, unlike GET, so driver locking expectations matter.

## Test/Build Signals
- Runtime extack reports unsupported WOL mode enablement and unsupported SecureOn password setting.
- No local unit tests exist.
