# Research: sources/linux/net/bluetooth/aosp.c

## Purpose
`aosp.c` implements support for Android Open Source Project vendor HCI extensions, currently focused on detecting vendor capabilities and enabling or disabling Bluetooth Quality Report events.

## Important APIs/data structures
The public functions are `aosp_do_open()`, `aosp_do_close()`, `aosp_has_quality_report()`, and `aosp_set_quality_report()`. Important wire structures are `struct aosp_rp_le_get_vendor_capa` and `struct aosp_bqr_cp`. Vendor opcodes are packed with OGF `0x3f`, using `0x153` for capabilities and `0x015e` for BQR.

## Control flow
On open, the function exits unless `hdev->aosp_capable` is set. It sends the vendor capabilities command synchronously, validates a base response length, logs the version, rejects versions below 0.95, requires at least 0.98 for quality reports, then sets `hdev->aosp_quality_report` if the controller advertises support. `aosp_set_quality_report()` checks that support flag and dispatches to add or clear BQR reporting with a synchronous HCI command.

## Dependencies
It depends on Bluetooth HCI core command helpers, `struct hci_dev` fields for AOSP capability state, skb lifetime, and Bluetooth logging helpers. It is included in the build only when `CONFIG_BT_AOSPEXT` is set.

## Integration points
`aosp.h` exposes the API or stubs. HCI device open/close paths outside this subset call `aosp_do_open()` and `aosp_do_close()`. Management or debug paths can call `aosp_set_quality_report()` after capability discovery.

## Risks
The response structure grows by AOSP version, so length checks must precede field access. The constants include spelling mistakes in macro names, but they are internal. The `event_mask` and interval fields in `struct aosp_bqr_cp` are assigned in CPU byte order even though the packed HCI payload contains multi-byte values, so endianness assumptions should be reviewed against controller expectations.

## Test/build signals
Build requires `CONFIG_BT_AOSPEXT`. Runtime signals include the AOSP version log, `hdev->aosp_quality_report` becoming true on capable controllers, `-EOPNOTSUPP` on unsupported controllers, and clean handling of short or failed command responses.
