# Research: sources/linux/drivers/usb/gadget/legacy/acm_ms.c

## Purpose
This file implements the legacy `g_acm_ms` composite gadget, combining a CDC ACM serial function with a mass-storage function in one USB configuration.

## Important APIs and Data Structures
Key objects are `device_desc`, `acm_ms_config_driver`, `f_acm_inst`, `f_acm`, `fi_msg`, `f_msg`, and mass-storage module parameter state `fsg_mod_data`. Main callbacks are `acm_ms_bind()`, `acm_ms_do_config()`, and `acm_ms_unbind()`.

## Control Flow
Bind obtains `acm` and `mass_storage` function instances, initializes mass-storage common state from module parameters, creates LUNs, assigns string IDs, allocates an OTG descriptor if needed, and registers one configuration. The configuration callback gets concrete functions from both instances and adds ACM first, then mass storage. Error paths remove or put functions and mass-storage resources in reverse order. Unbind releases functions, instances, and the OTG descriptor.

## Dependencies
The file depends on libcomposite, `u_serial.h`, `f_mass_storage.h`, mass-storage module parameter helpers, USB string allocation, OTG descriptor helpers, and composite option overwrite support.

## Integration Points
It uses the generic function registry in `functions.c` through `usb_get_function_instance()` and `usb_get_function()`. Kconfig symbol `USB_G_ACM_MS` and the legacy Makefile build it as `g_acm_ms`. Host-visible behavior depends on CDC ACM and mass-storage function implementations outside this file.

## Risks
Mass-storage setup has several resource steps that must unwind correctly. The mass-storage instance is marked `no_configfs`, so configuration is entirely module-parameter based. OTG descriptor lifetime is global and must be reset on failure and unbind. The driver uses fixed Linux Foundation IDs that must not be reused for incompatible protocols.

## Test and Build Signals
Build requires `USB_G_ACM_MS`, block support, `USB_F_ACM`, and `USB_F_MASS_STORAGE`. Runtime signals include enumeration as one composite configuration, a host serial port, a mass-storage LUN, correct module-parameter handling for storage, and clean unbind.
