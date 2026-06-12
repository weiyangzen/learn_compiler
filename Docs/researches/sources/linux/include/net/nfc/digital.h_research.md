# Research: sources/linux/include/net/nfc/digital.h

## Purpose
Declares the NFC Digital Protocol driver interface for polling, target mode, command completion, DEP exchange, CRC capability flags, and the state carried by a digital NFC device.

## Important APIs/Data Structures
`struct nfc_digital_ops`, `struct nfc_digital_dev`, `struct digital_poll_tech`, `struct digital_tg_mdaa_params`, `nfc_digital_allocate_device`, register/unregister helpers, and driver-data accessors.

Source inventory: 12 structs, 3 enums, 2 callback typedefs, 4 macros, and 9 function declarations or inline helpers. Representative structs: `digital_tg_mdaa_params`, `nfc_digital_dev`, `nfc_digital_ops`, `digital_poll_tech`, `nfc_dev`, `mutex`, `work_struct`, `list_head`, plus 4 more. Representative enums: `(anonymous)`. Representative macros: `DIGITAL_MDAA_NFCID1_SIZE`, `NFC_DIGITAL_POLL_MODE_COUNT_MAX`, `NFC_DIGITAL_DRV_CAPS_IN_CRC`, `NFC_DIGITAL_DRV_CAPS_TG_CRC`. Representative functions/helpers: `void`, `int`, `nfc_digital_allocate_device`, `nfc_digital_free_device`, `nfc_digital_register_device`, `nfc_digital_unregister_device`, `nfc_digital_set_parent_dev`, `nfc_digital_set_drvdata`, `nfc_digital_get_drvdata`.

## Control Flow
Digital drivers allocate an `nfc_digital_dev`, provide operation callbacks, register with the NFC core, and then the core drives poll-mode and target-mode state through work structs, delayed work, callback completion, and command timeout state.

## Dependencies
The header includes `<linux/skbuff.h>`, `<net/nfc/nfc.h>`. Its include guard is `__NFC_DIGITAL_H`. Conditional build behavior is present through `CONFIG_`.

## Integration Points
Bridges low-level digital controller drivers to `struct nfc_dev`, RF technology discovery, NFC-DEP data exchange, target mode activation, and local/remote general bytes handling.

## Risks
The callback and timeout state is asynchronous, so stale command contexts, incorrect CRC capability flags, or mismatched headroom/tailroom can corrupt frames or complete the wrong exchange.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nfc/digital.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
