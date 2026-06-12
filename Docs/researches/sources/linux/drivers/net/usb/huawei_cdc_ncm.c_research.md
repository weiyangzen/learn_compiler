# Research: sources/linux/drivers/net/usb/huawei_cdc_ncm.c

## Purpose

`huawei_cdc_ncm.c` is a `usbnet`-based WWAN driver for Huawei devices that use CDC NCM-like transport while exposing a vendor-specific interface layout and an embedded AT command channel. It binds CDC NCM networking and registers a CDC WDM subdriver for the encapsulated AT control port.

## Important APIs/data structures

- `struct huawei_cdc_ncm_state` is stored in `usbnet_dev->data`. It holds the CDC NCM context, an atomic runtime-PM reference count, the registered WDM subdriver, and control/data interface pointers.
- `huawei_cdc_ncm_bind` calls `cdc_ncm_bind_common` with Huawei-specific flags and optionally registers `usb_cdc_wdm`.
- `huawei_cdc_ncm_unbind` disconnects the WDM subdriver before unbinding CDC NCM.
- `huawei_cdc_ncm_suspend` and `huawei_cdc_ncm_resume` coordinate `usbnet` PM with the subdriver on the control interface.
- `huawei_cdc_ncm_info` wires the driver into the `usbnet` framework using NCM RX/TX fixups.

## Control flow

On probe, the generic `usbnet_probe` uses the `driver_info` entry from the USB ID table. Binding forces NCM alternate setting 1 and sets `CDC_NCM_FLAG_NDP_TO_END` plus `CDC_NCM_FLAG_PREFER_NTB32`, then delegates the core descriptor and endpoint setup to `cdc_ncm_bind_common`. If a status endpoint is present, the driver registers a WDM subdriver on the NCM control interface with a 1024-byte command buffer and AT-port type. Once WDM owns status handling, `usbnet_dev->status` is cleared to keep `usbnet` from consuming that descriptor.

Runtime PM requests from `usbnet` and from the WDM subdriver flow through `huawei_cdc_ncm_manage_power`, which increments or decrements `pmcount`, toggles `needs_remote_wakeup`, and briefly gets/puts the interface to apply the setting.

Suspend first runs `usbnet_suspend`; if this is the control interface, it then suspends the WDM subdriver. If subdriver suspend fails, it resumes `usbnet` to roll back. Resume runs the subdriver first when applicable, then resumes `usbnet`, and rolls the subdriver back to suspended state if `usbnet_resume` fails.

## Dependencies

The file depends on the `usbnet` framework, CDC NCM helpers, CDC WDM registration, USB runtime PM, and WWAN port typing. It does not implement packet framing itself; RX and TX packet handling are delegated to `cdc_ncm_rx_fixup` and `cdc_ncm_tx_fixup`.

## Integration points

- USB device matching is Huawei vendor `0x12d1` with vendor-specific interface class/subclass/protocol combinations.
- Registers as USB driver `huawei_cdc_ncm` using `usbnet_probe` and `usbnet_disconnect`.
- Integrates an AT command channel through `usb_cdc_wdm_register(..., WWAN_PORT_AT, ...)`.
- Presents network behavior through `usbnet` using flags `FLAG_NO_SETINT`, `FLAG_MULTI_PACKET`, and `FLAG_WWAN`.

## Risks

- The driver casts `usbnet_dev->data` to `struct huawei_cdc_ncm_state`; this relies on enough private storage in `usbnet`.
- WDM registration depends on `usbnet_dev->status` being available and large enough for device messages; devices with unusual descriptors may fail bind.
- PM sequencing spans both `usbnet` and WDM, so failures during suspend/resume must preserve matching device and subdriver states.
- Clearing `usbnet_dev->status` is intentional, but future changes in `usbnet` status handling could affect this ownership transfer.

## Test/build signals

- Build requires CDC NCM, CDC WDM, WWAN, USB, and `usbnet` interfaces to be available.
- Probe tests should verify WDM AT port creation, NCM netdev creation, and correct behavior when no status endpoint is available.
- Runtime validation should include NCM data transfer, AT command exchange over WDM, runtime autosuspend/resume, system suspend/resume, and reset-resume.
