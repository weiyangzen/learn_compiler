# Research: sources/linux/drivers/nfc/st-nci/vendor_cmds.c

## Purpose

This file registers STMicroelectronics proprietary NFC vendor commands for ST-NCI controllers. It exposes factory mode, HCI pipe management, device-management commands, firmware-update helpers, loopback, measurement commands, and manufacturer-specific data to userspace through the NFC vendor command interface.

## Important APIs/Data Structures

- `st_nci_vendor_cmds` is the vendor command table registered with `nci_set_vendor_cmds`.
- `struct get_param_data` carries gate and parameter IDs for HCI get-param.
- Command handlers wrap `nci_hci_send_cmd`, `nci_hci_get_param`, `nci_nfcc_loopback`, and NFC vendor reply skb allocation.
- `st_nci_factory_mode` toggles `ST_NCI_FACTORY_MODE` in `struct st_nci_info`.

## Control Flow

Initialization registers the command table. Simple commands forward payloads to the device-management gate. Get-info, get-data, get-param, measurement, value-comparison, loopback, and manufacturer-specific handlers allocate a vendor reply skb, copy returned data into `NFC_ATTR_VENDOR_DATA`, and send the reply. Firmware-update start marks `dev->fw_download_in_progress`; direct-load is accepted only while that flag is set and then clears it. Reset sends the device-management reset command and waits 200 ms.

## Dependencies

The file depends on generic netlink/NFC vendor command APIs, NCI core helpers, NCI HCI helpers, ST-NCI private constants, and secure access to `nfc_dev` firmware-download state.

## Integration Points

`core.c` calls `st_nci_vendor_cmds_init` before registering the NCI device. Userspace sends NFC vendor commands using ST's OUI and the enum subcommands from `st-nci.h`. Factory mode affects secure-element discovery in `se.c`.

## Risks

Many handlers pass userspace-provided payloads directly to proprietary HCI commands, so data length validation is command-specific and sparse. Firmware-update state is a single boolean on `nfc_dev`; failed or unexpected command ordering can leave later direct-load commands rejected. Reply allocation and `nla_put` failures must free both vendor reply and device response skbs.

## Test/Build Signals

Build signals include vendor subcommand enum values resolving from `st-nci.h` and `nci_set_vendor_cmds` linkage. Runtime signals include successful factory-mode toggling, HCI DM get/set replies, firmware update start/direct-load/end sequencing, loopback echo replies, and manufacturer-specific info returned in vendor data.
