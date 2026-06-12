# Research: sources/linux/drivers/usb/gadget/function/g_zero.h

## Purpose
`g_zero.h` declares shared constants, option structures, and helper prototypes for Gadget Zero and its source/sink and loopback functions. It is a coordination header, not a full implementation.

## Important APIs/data structures
The header defines default queue lengths, buffer sizes, and isochronous endpoint parameters such as `GZERO_BULK_BUFLEN`, `GZERO_QLEN`, and `GZERO_ISOC_MAXPACKET`. `struct usb_zero_options` carries module-wide source/sink settings. `struct f_ss_opts` and `struct f_lb_opts` wrap `usb_function_instance`, configfs-visible parameters, a mutex, and a refcount. Prototypes include `lb_modinit()`, `lb_modexit()`, and `disable_endpoints()`.

## Control flow
There is no executable control flow in this header. Implementations consume the option structures during function-instance allocation, binding, and endpoint setup, and use `disable_endpoints()` to shut down in/out and isochronous endpoints as a group.

## Dependencies
The file assumes composite gadget types such as `struct usb_function_instance`, `struct usb_composite_dev`, and `struct usb_ep` are visible to includers. It also assumes standard kernel mutex support for the option structures.

## Integration points
The header links the Gadget Zero composite driver to the loopback and source/sink function drivers. Configfs code uses the option structures to protect attribute changes against active symlinks or bound functions.

## Risks
Because this is a shared header, structure layout changes affect multiple Gadget Zero functions. Refcount and mutex fields must be used consistently by configfs attributes to avoid changing endpoint parameters while a function is active.

## Test/build signals
Build signals are successful compilation of Gadget Zero, loopback, and source/sink functions. Runtime signals are correct propagation of defaults into configfs/module parameters and clean endpoint disable behavior during disconnect or configuration changes.
