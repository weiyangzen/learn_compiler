# Research: sources/linux/drivers/usb/gadget/legacy/serial.c

## Purpose

`serial.c` implements the legacy USB serial gadget `g_serial`. It can expose CDC ACM, CDC OBEX, or generic vendor-specific serial ports using the shared `u_serial` function framework.

## Important APIs and Data Structures

`device_desc`, `serial_config_driver`, string tables, `fi_serial[]`, and `f_serial[]` define the composite wrapper. Module parameters select `use_acm`, `use_obex`, `n_ports`, and runtime `enable`. The `enable` parameter uses custom `kernel_param_ops` to register or unregister the composite driver after module init.

## Control Flow

`gserial_init()` chooses descriptor class, product ID, configuration label, and configuration value based on `use_acm`/`use_obex`; if enabled, it probes the composite driver. `gs_bind()` allocates string IDs, optional OTG descriptors, then calls `serial_register_ports()` with the selected function name. That helper creates the configuration, obtains one function instance and function per port, and adds each function. `gs_unbind()` releases all functions and instances. `gserial_cleanup()` unregisters if currently enabled.

## Dependencies

The file depends on USB composite core, `u_serial.h`, TTY-related headers, module parameter parsing, and function implementations named `acm`, `obex`, or `gser`.

## Integration Points

It integrates with the composite core through explicit `usb_composite_probe()` and `usb_composite_unregister()` instead of `module_usb_composite_driver()`, enabling runtime toggling. Serial data paths are implemented by the selected function and `u_serial`.

## Risks

`n_ports` must stay within `MAX_U_SERIAL_PORTS` expectations from the function layer. Runtime enable/disable can race with user expectations of TTY presence. Product IDs and class codes are mutually tied to the selected function type, so changing defaults can alter host driver binding.

## Test and Build Signals

Build with serial, ACM, OBEX, and/or generic serial functions as needed. Runtime tests should cover each mode, multiple ports, host TTY creation, data transfer, `enable=0` load followed by enabling through sysfs/module parameter, and unload after active host sessions.
