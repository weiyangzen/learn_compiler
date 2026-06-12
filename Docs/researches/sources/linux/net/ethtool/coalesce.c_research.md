# Research: sources/linux/net/ethtool/coalesce.c

## Purpose
This file implements ethtool netlink get/set support for interrupt coalescing parameters, kernel coalescing extensions, and optional DIM IRQ moderation profiles.

## Important APIs and Data Structures
Important structures are `coalesce_req_info`, `coalesce_reply_data`, `struct ethtool_coalesce`, `struct kernel_ethtool_coalesce`, `struct dim_irq_moder`, and `struct dim_cq_moder`. Public objects include `ethnl_coalesce_get_policy`, `ethnl_coalesce_set_policy`, and `ethnl_coalesce_request_ops`. Helper functions map attribute IDs to `supported_coalesce_params` bits, emit supported values, parse DIM profiles, and update individual fields.

## Control Flow
GET checks `get_coalesce`, records supported parameters, calls the driver, emits only supported or nonzero fields, and optionally serializes RX/TX DIM profiles under RCU. SET first validates that `get_coalesce`/`set_coalesce` exist and that every supplied attribute is supported by the driver or active DIM profile flags. It then reads current settings, applies scalar attributes, updates profile arrays by copying old profiles and replacing them with RCU assignment, updates adaptive/CQE mode fields separately, and calls `set_coalesce`. If a request changes both mode and parameters, the handler may call the driver twice so mode resets do not discard requested parameter updates.

## Dependencies
The file depends on `linux/dim.h`, ethtool netlink helpers, driver coalesce ops, netlink nested attribute parsing, and RCU for profile pointer replacement. Static assertions tie ethtool coalesce bit definitions to netlink attribute offsets.

## Integration Points
Drivers advertise supported mutable fields through `supported_coalesce_params`; this handler enforces that contract. DIM-aware devices expose profile arrays through `dev->irq_moder`. Notifications use `ETHTOOL_MSG_COALESCE_NTF`.

## Risks
Attribute-to-mask alignment is critical and guarded by build-time assertions. Profile parsing assumes no more than `NET_DIM_PARAMS_NUM_PROFILES` entries are provided; malformed nesting or unsupported profile fields must reject cleanly. RCU replacement must not leak or free active profile data prematurely. The dual-call mode/parameter logic is subtle but protects driver behavior.

## Test and Build Signals
Build signals include static assertion failures if enum values drift. Runtime signals include `COALESCE_GET` matching supported driver values, unsupported attributes returning extack errors, profile changes appearing in subsequent GET replies, and successful mode-plus-parameter updates.
