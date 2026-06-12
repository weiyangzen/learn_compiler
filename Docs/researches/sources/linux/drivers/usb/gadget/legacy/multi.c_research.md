# Research: sources/linux/drivers/usb/gadget/legacy/multi.c

## Purpose

`multi.c` implements the legacy multifunction composite gadget `g_multi`, combining serial, Ethernet, and mass-storage functions. Depending on Kconfig, it exposes RNDIS and/or CDC ECM configurations, each with ACM serial and mass storage.

## Important APIs and Data Structures

`device_desc` advertises a USB miscellaneous/IAD style composite device. `strings_dev` supplies product and configuration strings. Function instances include `fi_acm`, `fi_msg`, and conditionally `fi_ecm`/`fi_rndis`. Function pointers are kept per configuration so unbind can release each obtained function. Mass-storage settings are held in `fsg_mod_data`; Ethernet module parameters come from `USB_ETHERNET_MODULE_PARAMETERS()`.

## Control Flow

`multi_bind()` validates ECM support, obtains Ethernet instances according to Kconfig, applies qmult and MAC address options, optionally shares one netdev between ECM and RNDIS, obtains ACM and mass-storage instances, configures FSG buffers/LUNs/inquiry data, allocates strings and OTG descriptors, then registers RNDIS and CDC configurations. Each configuration callback obtains functions in protocol order and adds them to the configuration, unwinding on failure. `multi_unbind()` releases functions, instances, and the OTG descriptor.

## Dependencies

The file depends on composite core, `u_serial.h`, `u_ecm.h`, `u_rndis.h`, `u_ether.h`, `rndis.h`, and `f_mass_storage.h`. It also depends on Kconfig symbols `CONFIG_USB_G_MULTI_RNDIS` and `CONFIG_USB_G_MULTI_CDC`.

## Integration Points

Composite binding registers multiple configurations through `usb_add_config()`. Ethernet integration uses gether helpers and, when both ECM and RNDIS are present, `rndis_borrow_net()` to share network state. Mass storage integrates through FSG common setup and sysfs.

## Risks

The conditional build matrix creates many error paths. Shared ECM/RNDIS netdev ownership is delicate. Function references are duplicated per configuration and must be released symmetrically. Controllers without ECM-compatible endpoint capabilities are rejected early.

## Test and Build Signals

Build both RNDIS and CDC variants where possible. Runtime checks should verify the expected configurations appear, ACM ports enumerate, the Ethernet link receives configured MAC addresses, mass-storage LUNs function, and unload releases all function instances. Test the dual ECM/RNDIS case specifically for single netdev registration and no double-free on bind failure.
