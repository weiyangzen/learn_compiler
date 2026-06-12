# Research: sources/linux/include/net/nfc/nfc.h

## Purpose
Defines the generic NFC device model exported to NFC drivers and the NFC netlink/core layers, including target records, secure elements, vendor commands, and high-level driver operations.

## Important APIs/Data Structures
`struct nfc_ops`, `struct nfc_dev`, `struct nfc_target`, `struct nfc_se`, `struct nfc_vendor_cmd`, allocation/register/unregister helpers, target discovery/loss APIs, DEP and target-mode notifications, secure element helpers, and SKB allocation helpers.

Source inventory: 16 structs, 1 enums, 2 callback typedefs, 13 macros, and 34 function declarations or inline helpers. Representative structs: `nfc_phy_ops`, `nfc_dev`, `nfc_target`, `nfc_ops`, `sk_buff`, `nfc_se`, `list_head`, `nfc_evt_transaction`, plus 8 more. Representative enums: `nfc_attrs`. Representative macros: `nfc_dbg`, `nfc_info`, `nfc_err`, `NFC_TARGET_IDX_ANY`, `NFC_MAX_GT_LEN`, `NFC_ATR_RES_GT_OFFSET`, `NFC_ATR_REQ_GT_OFFSET`, `NFC_MIN_AID_LENGTH`, `NFC_MAX_AID_LENGTH`, `NFC_MAX_PARAMS_LENGTH`, plus 3 more. Representative functions/helpers: `void`, `nfc_allocate_device`, `nfc_free_device`, `nfc_register_device`, `nfc_unregister_rfkill`, `nfc_remove_device`, `nfc_unregister_device`, `nfc_set_parent_dev`, `nfc_set_drvdata`, `nfc_get_drvdata`, plus 24 more.

## Control Flow
A controller driver registers an `nfc_dev` with supported protocols and callbacks. The core invokes device up/down, polling, activation, transceive, firmware, and secure-element callbacks, while drivers report discovered targets, link state, received target-mode data, and SE events back upward.

## Dependencies
The header includes `<linux/nfc.h>`, `<linux/device.h>`, `<linux/skbuff.h>`. Its include guard is `__NET_NFC_H`. No major conditional compilation branch is visible in this header.

## Integration Points
The central contract between NFC transports/controllers, generic netlink user space, rfkill, firmware download paths, secure element management, and raw NFC sockets.

## Risks
Target indexes, active target lifetime, generic-netlink command context, rfkill shutdown, and callback completion semantics are shared across drivers and user space; mistakes can leak SKBs or report stale targets.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nfc/nfc.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
