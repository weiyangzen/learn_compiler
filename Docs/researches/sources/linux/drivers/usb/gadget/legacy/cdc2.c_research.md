# Research: sources/linux/drivers/usb/gadget/legacy/cdc2.c

## Purpose
This file implements the legacy `g_cdc` composite gadget with CDC ECM Ethernet and CDC ACM serial functions in a single configuration.

## Important APIs and Data Structures
Key state includes `device_desc`, `cdc_config_driver`, `fi_ecm`/`f_ecm`, `fi_serial`/`f_acm`, string tables, and optional OTG descriptors. Main callbacks are `cdc_bind()`, `cdc_do_config()`, and `cdc_unbind()`.

## Control Flow
Bind first verifies that the gadget controller can support ECM, obtains the `ecm` function instance, applies Ethernet module parameters to the network object, obtains the `acm` instance, assigns string IDs, creates an OTG descriptor if needed, and registers one configuration. The configuration callback adds ECM first and ACM second, unwinding the ECM function if ACM setup fails. Unbind releases both functions and instances.

## Dependencies
The file depends on libcomposite, Ethernet helper headers `u_ether.h` and `u_ecm.h`, serial helper `u_serial.h`, USB string and OTG helpers, and module parameters from `USB_ETHERNET_MODULE_PARAMETERS()`.

## Integration Points
`USB_CDC_COMPOSITE` builds this file as `g_cdc`. The function registry provides `ecm` and `acm` functions. The host sees a composite CDC device with both a network interface and serial port.

## Risks
The driver fails early on controllers that cannot support ECM; there is no CDC-subset fallback in this file. Network address parameters must be valid or defaults remain. Error paths must avoid leaking functions if the second function fails after the first has been added.

## Test and Build Signals
Build requires `NET`, `TTY`, `USB_F_ECM`, `USB_F_ACM`, and libcomposite. Runtime signals include successful ECM support detection, host network interface creation, CDC ACM serial enumeration, and correct cleanup on configuration failure and unbind.
