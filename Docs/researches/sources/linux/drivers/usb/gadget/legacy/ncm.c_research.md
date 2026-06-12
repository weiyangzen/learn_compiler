# Research: sources/linux/drivers/usb/gadget/legacy/ncm.c

## Purpose

`ncm.c` is the legacy CDC NCM Ethernet gadget wrapper. It creates a one-configuration composite device and delegates packet framing and network behavior to the `ncm` function.

## Important APIs and Data Structures

The key objects are `device_desc`, `ncm_config_driver`, string tables, `f_ncm_inst`, and `f_ncm`. The NCM function options are accessed through `struct f_ncm_opts`, primarily to configure the underlying gether network object with queue multiplier and host/device MAC addresses.

## Control Flow

`gncm_bind()` obtains the NCM function instance, applies Ethernet module parameters, allocates string IDs, creates an optional OTG descriptor, and registers the single configuration. `ncm_do_config()` attaches OTG descriptors if needed, obtains the concrete NCM function, and adds it. `gncm_unbind()` releases the function, instance, and OTG descriptor.

## Dependencies

The file depends on USB composite core, `u_ether.h`, `u_ncm.h`, gether helpers, and the composite option macro for overriding device fields.

## Integration Points

It registers as `g_ncm` through `module_usb_composite_driver()`. Host-visible networking is supplied by the NCM function and the gadget Ethernet helpers. Module parameters can override MAC addresses, qmult, and composite descriptor fields.

## Risks

Only wrapper-level validation occurs here; endpoint suitability and NCM descriptor correctness are handled in the function implementation. Bad MAC parameters can leave random or default addresses. OTG descriptor allocation and function reference cleanup are the main local failure risks.

## Test and Build Signals

Build with the NCM function enabled. Runtime signals include `g_ncm` binding, one "CDC Ethernet (NCM)" configuration, a host NCM network interface, correct MAC addresses, IP traffic across the link, and clean unload with `usb_put_function()`/`usb_put_function_instance()` paths exercised.
