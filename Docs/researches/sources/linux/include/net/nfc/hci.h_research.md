# Research: sources/linux/include/net/nfc/hci.h

## Purpose
Defines the NFC HCI device abstraction, HCI pipes/gates, HCI command/event constants, and the driver operations needed to speak HCI over an LLC transport.

## Important APIs/Data Structures
`struct nfc_hci_ops`, `struct nfc_hci_dev`, `struct nfc_hci_gate`, `struct nfc_hci_pipe`, `struct nfc_hci_init_data`, HCI allocation/register helpers, parameter accessors, command/event senders, and receive entry points.

Source inventory: 15 structs, 1 enums, 1 callback typedefs, 55 macros, and 27 function declarations or inline helpers. Representative structs: `nfc_hci_dev`, `nfc_hci_ops`, `nfc_target`, `sk_buff`, `nfc_hci_gate`, `nfc_hci_pipe`, `nfc_hci_init_data`, `nfc_dev`, plus 7 more. Representative enums: `(anonymous)`. Representative macros: `NFC_HCI_DO_NOT_CREATE_PIPE`, `NFC_HCI_INVALID_PIPE`, `NFC_HCI_INVALID_GATE`, `NFC_HCI_INVALID_HOST`, `NFC_HCI_LINK_MGMT_PIPE`, `NFC_HCI_ADMIN_PIPE`, `NFC_HCI_MAX_CUSTOM_GATES`, `NFC_HCI_MAX_PIPES`, `NFC_HCI_MAX_GATES`, `NFC_HCI_HOST_CONTROLLER_ID`, plus 45 more. Representative functions/helpers: `int`, `nfc_hci_allocate_device`, `nfc_hci_free_device`, `nfc_hci_register_device`, `nfc_hci_unregister_device`, `nfc_hci_set_clientdata`, `nfc_hci_get_clientdata`, `nfc_hci_set_vendor_cmds`, `nfc_set_vendor_cmds`, `nfc_hci_driver_failure`, plus 17 more.

## Control Flow
A driver binds HCI ops and init data, an LLC transports frames, HCI responses/commands/events are demultiplexed by pipe and gate, and the core manages pending messages, cmd/result wait queues, and pipe reset or connect/disconnect sequences.

## Dependencies
The header includes `<linux/skbuff.h>`, `<net/nfc/nfc.h>`. Its include guard is `__NET_HCI_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by NFC HCI controller drivers, LLC implementations, vendor command tables, admin/link-management gates, reader gates, and the generic NFC core target discovery path.

## Risks
Pipe and gate IDs have reserved invalid values; reusing them incorrectly can break routing. Pending message completion, mutex-protected command state, and vendor callback ownership need careful serialization.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nfc/hci.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
