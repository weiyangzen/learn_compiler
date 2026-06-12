# Research: sources/linux/net/nfc/hci/Kconfig

## Purpose
`hci/Kconfig` defines configuration for the NFC HCI implementation and the optional SHDLC link layer used by some HCI-based NFC drivers.

## Important APIs/data structures
- `config NFC_HCI` enables the kernel NFC HCI implementation when the NFC core is enabled.
- `config NFC_SHDLC` enables SHDLC support, depends on `NFC_HCI`, and selects `CRC_CCITT`.

## Control flow
Kconfig exposes `NFC_HCI` under the NFC menu. If HCI is enabled, `NFC_SHDLC` can be selected for drivers requiring that link layer.

## Dependencies
The symbols depend on `NFC` and `NFC_HCI`; SHDLC also depends on CRC-CCITT support. The HCI Makefile consumes these symbols to include HCI and optional SHDLC objects.

## Integration points
HCI-based NFC drivers depend on `NFC_HCI`, and SHDLC-using drivers require `NFC_SHDLC`. The top-level NFC Kconfig includes this file.

## Risks
If `NFC_SHDLC` does not select the CRC helper, SHDLC builds or runtime frame checks can fail. If driver dependencies omit `NFC_HCI`/`NFC_SHDLC`, users can select invalid build combinations.

## Test/build signals
Build signals include `CONFIG_NFC_HCI=y/m` building `hci.o` and `CONFIG_NFC_SHDLC=y` adding `llc_shdlc.o` plus CRC-CCITT availability.
