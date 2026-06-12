# Research: sources/linux/drivers/usb/gadget/legacy/nokia.c

## Purpose

`nokia.c` implements the legacy Nokia N900 PC-Suite composite gadget. It assembles two configurations that differ mainly in power attributes, combining Phonet, OBEX, ACM, ECM, and mass storage where available.

## Important APIs and Data Structures

The file defines `device_desc`, two `usb_configuration` objects for 500 mA bus-powered and 100 mA self-powered modes, string descriptors, optional function pointers per configuration, and function instances for Phonet, two OBEX functions, ACM, ECM, and mass storage. `fsg_mod_data` defaults to two removable LUNs with stalls disabled.

## Control Flow

`nokia_bind()` allocates string IDs, requires alternate-setting support, obtains optional Phonet/OBEX instances, obtains required ACM/ECM/mass-storage instances, configures FSG buffers, LUNs, and inquiry strings, then registers both configurations. `nokia_bind_config()` obtains functions for a specific configuration, adds optional functions first, then required ACM, ECM, and mass storage, and records the function objects in per-config globals. `nokia_unbind()` releases all recorded functions and instances.

## Dependencies

Dependencies include USB composite core, `u_serial.h`, `u_ether.h`, `u_phonet.h`, `u_ecm.h`, `f_mass_storage.h`, gether module parameters, and gadget alternate-setting support.

## Integration Points

The composite core invokes configuration bind callbacks. The mass-storage function exposes LUN sysfs and media behavior. ECM contributes a network interface, ACM creates serial ports, and optional Phonet/OBEX functions provide Nokia-specific communication channels.

## Risks

Optional functions can fail independently and are tolerated, while required functions abort binding. The two configurations duplicate function acquisition, creating complex cleanup paths. The driver rejects gadgets without altsetting support. Power descriptors must stay consistent with the advertised configuration mode.

## Test and Build Signals

Build with required ACM, ECM, and mass-storage functions, and optionally Phonet/OBEX. Runtime tests should verify two configurations, host enumeration as Nokia IDs, usable serial/network/storage functions in both configurations, behavior when optional functions are unavailable, and bind-failure cleanup for second-configuration errors.
