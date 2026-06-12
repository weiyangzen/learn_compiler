# Research: sources/linux/drivers/usb/gadget/function/f_obex.c

## Purpose

`f_obex.c` implements a USB CDC OBEX composite gadget function. It does not implement the OBEX protocol itself; instead it exposes a TTY-like byte stream over a CDC OBEX control interface plus a CDC data interface so user space can run the actual OBEX server in raw mode. Enumeration is held in a deactivated state until the serial line user opens the backing `gserial` port, allowing the gadget to avoid presenting an unusable function.

## Important APIs/Data Structures

The core state is `struct f_obex`, which embeds `struct gserial port` and tracks the dynamically assigned control/data interface numbers, current alternate setting, and `ttyGS` port number. The function is exposed through `obex->port.func`, so `func_to_obex()` and `port_to_obex()` bridge between composite USB and generic serial callbacks.

Descriptor state includes CDC OBEX strings, a communication-class control interface, a data interface with alternate setting 0 as a no-endpoint inactive mode, and alternate setting 1 with bulk IN/OUT endpoints. `obex_cdc_header_desc`, `obex_cdc_union_desc`, and `obex_desc` advertise CDC header, union, and OBEX functional descriptors. Full-speed and high-speed descriptor arrays are assigned by `usb_assign_descriptors()`.

Configfs uses `struct f_serial_opts`, `obex_alloc_inst()`, `obex_free_inst()`, and the read-only `port_num` attribute. Line allocation uses `gserial_alloc_line_no_console()` and release uses `gserial_free_line()`.

## Control Flow

`obex_alloc_inst()` allocates a serial line and initializes the configfs group. `obex_alloc()` creates the per-function object, copies the allocated port number, sets `gserial` connect/disconnect callbacks, assigns composite callbacks, and marks `bind_deactivated = true`.

`obex_bind()` checks that the UDC supports alternate settings, attaches strings, allocates two interface IDs, patches the CDC union descriptor, autoconfigures the bulk endpoints, mirrors endpoint addresses into high-speed descriptors, and assigns the descriptor tables.

`obex_set_alt()` is the operational switch. The control interface only accepts alternate setting 0. The data interface accepts alternate settings 0 and 1, disconnects an already enabled serial port on reset, configures endpoint descriptors by speed if needed, and calls `gserial_connect()` only for alternate setting 1. `obex_disable()` always disconnects the serial port. `obex_connect()` and `obex_disconnect()` map serial open/close activity to `usb_function_activate()` and `usb_function_deactivate()`.

## Dependencies

This file depends on Linux USB composite gadget APIs, CDC descriptor definitions, and `u_serial.h` for `struct gserial`, TTY line allocation, and connect/disconnect helpers. It assumes the composite core will route standard requests and interface alternate setting requests to the function callbacks. It also depends on `gadget_is_altset_supported()` because the OBEX data interface requires alternate settings.

## Integration Points

The function registers as `obex` through `DECLARE_USB_FUNCTION_INIT(obex, ...)`, making it available to configfs gadget composition. It integrates with the generic serial function framework for `/dev/ttyGS*` style transport, with configfs through the function instance group, and with the USB composite framework through bind, set-alt, get-alt, disable, unbind, and free callbacks.

## Risks

The descriptor objects are static and patched during bind, so multiple simultaneous instances depend on descriptor-copy behavior and careful bind sequencing. Endpoint descriptors are reset to `NULL` on speed-configuration failure, but partial bind failures still rely on composite cleanup. The OBEX protocol is intentionally not validated in kernel space, so correctness and security of OBEX framing live in user space. The function cannot work on UDCs without alternate setting support.

## Test/Build Signals

Build coverage comes from compiling the USB gadget function set with the OBEX function enabled and resolving `u_serial` symbols. Runtime signals include successful configfs creation of `functions/obex.*`, a stable `port_num`, enumeration with CDC OBEX and CDC data descriptors, `SET_INTERFACE` to alt 1 opening the bulk endpoints, and serial open/close causing function activation/deactivation. Negative tests should cover UDCs without altsetting support and invalid alternate setting requests returning `-EINVAL`.
