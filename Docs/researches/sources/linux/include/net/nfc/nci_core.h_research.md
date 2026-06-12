# Research: sources/linux/include/net/nfc/nci_core.h

## Purpose
Declares the Linux NCI core device state machine, driver callback interface, request machinery, HCI-over-NCI support, SPI helper state, and UART driver hooks.

## Important APIs/Data Structures
`struct nci_dev`, `struct nci_ops`, `struct nci_driver_ops`, connection and HCI data structures, `nci_allocate_device`, `nci_request`, `nci_core_cmd`, reset/init/config helpers, packet dispatch functions, SPI and UART helper APIs.

Source inventory: 25 structs, 4 enums, 0 callback typedefs, 46 macros, and 56 function declarations or inline helpers. Representative structs: `nci_dev`, `nci_driver_ops`, `nci_ops`, `sk_buff`, `nci_conn_info`, `list_head`, `dest_spec_params`, `nci_hci_gate`, plus 17 more. Representative enums: `nci_flag`, `nci_state`, `nci_uart_driver`. Representative macros: `NCI_RESET_TIMEOUT`, `NCI_INIT_TIMEOUT`, `NCI_SET_CONFIG_TIMEOUT`, `NCI_RF_DISC_TIMEOUT`, `NCI_RF_DISC_SELECT_TIMEOUT`, `NCI_RF_DEACTIVATE_TIMEOUT`, `NCI_CMD_TIMEOUT`, `NCI_DATA_TIMEOUT`, `NCI_MAX_SUPPORTED_RF_INTERFACES`, `NCI_MAX_DISCOVERED_TARGETS`, plus 36 more. Representative functions/helpers: `nci_allocate_device`, `nci_free_device`, `nci_register_device`, `nci_unregister_device`, `nci_request`, `nci_prop_cmd`, `nci_core_cmd`, `nci_core_reset`, `nci_core_init`, `nci_recv_frame`, plus 46 more.

## Control Flow
Drivers allocate/register an `nci_dev`; the core runs reset/init/config/discovery requests with timeouts, sends commands/data via driver ops, receives SKBs through `nci_recv_frame`, and dispatches response, notification, or data handlers under state flags and workqueues.

## Dependencies
The header includes `<linux/interrupt.h>`, `<linux/skbuff.h>`, `<linux/tty.h>`, `<net/nfc/nfc.h>`, `<net/nfc/nci.h>`. Its include guard is `__NCI_CORE_H`. Conditional build behavior is present through `CONFIG_`.

## Integration Points
Connects NCI transport drivers to the generic NFC core, the NCI packet definitions, NFCEE management, HCI-over-NCI pipes/gates, SPI controllers, and NCI UART line disciplines.

## Risks
State flags, request completion, workqueue ordering, data credits, and connection-id tables are concurrency-sensitive. Optional HCI/SPI/UART sections have conditional behavior that must be preserved across configs.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nfc/nci_core.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
