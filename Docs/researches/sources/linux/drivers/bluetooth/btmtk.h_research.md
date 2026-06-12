# Research: sources/linux/drivers/bluetooth/btmtk.h

## Purpose
Defines MediaTek Bluetooth firmware names, WMT/HCI packet formats, register-command payloads, transport-private shared state, and the exported API surface used by MediaTek SDIO/UART/USB drivers.

## Important APIs/data structures
- Firmware-name macros identify the blob set for MT7622, MT7663, MT7668, MT7922, MT7902, MT7961, MT7925, and MT7927.
- WMT constants and enums define operation codes (`BTMTK_WMT_PATCH_DWNLD`, `BTMTK_WMT_FUNC_CTRL`, `BTMTK_WMT_REGISTER`, etc.) and status values (`BTMTK_WMT_PATCH_DONE`, `BTMTK_WMT_ON_DONE`, etc.).
- Packed wire-format structs: `btmtk_wmt_hdr`, `btmtk_hci_wmt_cmd`, `btmtk_hci_wmt_evt`, `btmtk_hci_wmt_evt_funcc`, `btmtk_hci_wmt_evt_reg`, `btmtk_tci_sleep`, `btmtk_wakeon`, `btmtk_sco`, `reg_read_cmd`, and `reg_write_cmd`.
- `struct btmtk_hci_wmt_params` is the transport-neutral request object passed into WMT sync helpers.
- `struct btmtk_coredump_info` and `struct btmtk_data` hold shared runtime state for coredump, device identity, transport flags, USB interfaces/endpoints, and ISO buffering.
- Function-pointer typedefs `btmtk_reset_sync_func_t` and `wmt_cmd_sync_func_t` define the transport hooks consumed by shared helpers.

## Control flow
- The header has no executable logic, but it defines the shared protocol contract that all MediaTek transports follow.
- The WMT enums drive setup/reset/download state machines in the `.c` files by standardizing operation numbers and status values.
- `struct btmtk_data` centralizes flag bits for vendor-event waits, firmware-loaded state, hardware-reset state, and ISO-over-interrupt enablement, which allows transport-specific code to coordinate with shared helpers.
- The `#if IS_ENABLED(CONFIG_BT_MTK)` block exposes the real helper prototypes, while the `#else` block supplies inline stubs that fail cleanly when MediaTek support is not built.

## Dependencies
- Depends on Bluetooth and USB core types such as `struct hci_dev`, `struct sk_buff`, `struct usb_device`, `struct usb_interface`, `struct urb`, and `usb_complete_t`.
- Depends on kernel scalar types and endianness annotations for the packed command/event structures.

## Integration points
- Included by MediaTek transport drivers (`btmtksdio.c`, `btmtkuart.c`, and USB-oriented code using the shared helpers).
- Exposes a stable internal API for firmware setup, coredump processing, BDADDR programming, reset handling, and USB suspend/resume hooks.
- Encodes register constants for reset and pinmux programming that transport drivers invoke through the shared or local register-access helpers.

## Risks
- Many fields are wire-format packed structures; any mismatch between the struct definitions and firmware expectations breaks setup in opaque ways.
- `struct btmtk_data` mixes generic and USB-specific members, so transports must initialize only the subset they actually use and avoid assuming every field is valid.
- The stubbed `#else` implementations can hide configuration mistakes until runtime because the code still compiles but returns `-EOPNOTSUPP`.

## Test/build signals
- Build signals are the `CONFIG_BT_MTK` conditional exports and the fact that all consumers compile against the same WMT type definitions.
- Runtime signals include transport code being able to interpret WMT events, fill `struct btmtk_data`, and call the shared helpers without protocol-size mismatches.
