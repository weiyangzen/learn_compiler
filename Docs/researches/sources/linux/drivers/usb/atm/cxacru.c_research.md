# Research: sources/linux/drivers/usb/atm/cxacru.c

## Purpose
This file implements the Conexant AccessRunner USB ADSL modem mini-driver on top of `usbatm`. It handles firmware upload, command-channel transactions, sysfs line/config attributes, ADSL start/stop, status polling, and USB device matching.

## Important APIs and Data Structures
`struct cxacru_data` stores the `usbatm` instance, modem type, line status, delayed polling work, card-info array, command buffers, URBs, completions, and serialization mutexes. `struct cxacru_modem_type` supplies PLL values and whether a boot ROM patch is needed. `cxacru_cm()` implements the firmware command-management protocol using command-size packets over bulk or interrupt endpoints. `CXACRU_ALL_FILES()` generates sysfs attributes for rates, status, errors, line control, and config writes.

## Control Flow
Probe filters out Ethernet-router devices, then calls `usbatm_usb_probe()`. Bind allocates command URBs/buffers, validates endpoints, fills command URBs, initializes polling, stores driver data, and skips heavy init if `CARD_GET_STATUS` already works. Heavy init requests firmware, writes PLL/SDRAM values, uploads firmware and optional boot ROM patch, stores a signature, starts firmware execution, clears halts, and validates card status. ATM start reads the MAC address, starts the ADSL line, and begins polling. Polling reads card info and updates ATM link signal/rate. Unbind stops polling and frees command resources.

## Dependencies
The driver depends on USB core, firmware loader, `usbatm`, ATM signaling, delayed work, completions, sysfs device groups, and AccessRunner-specific command IDs and firmware names.

## Integration Points
It registers as USB driver `cxacru` with many VID/PID entries and uses `struct usbatm_driver` with `bulk_in`, `bulk_out`, `rx_padding=3`, and `tx_padding=11`. Sysfs attributes hang from the USB interface via `.dev_groups`.

## Risks
Firmware files `cxacru-fw.bin` and sometimes `cxacru-bp.bin` are required. Sysfs writes require `CAP_NET_ADMIN` but still send raw configuration pairs to device firmware. The command protocol has custom timeout/unlink handling and shared URBs, so serialization is critical. Poll-state shutdown uses `BUG_ON()` for an impossible state.

## Test and Build Signals
Build coverage requires `USB_CXACRU`, `USB_ATM`, firmware loader, and sysfs support. Runtime signals include firmware upload success, MAC retrieval, line-state sysfs updates, ADSL start/stop/restart via `adsl_state`, valid UIO-style ATM data flow through `usbatm`, and clean disconnect during active polling.
