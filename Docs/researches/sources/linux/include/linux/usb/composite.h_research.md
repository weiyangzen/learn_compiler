# Research: sources/linux/include/linux/usb/composite.h

## Purpose
This header defines the USB gadget composite framework, which lets one gadget expose multiple functions and configurations through a common control and descriptor lifecycle.

## Important APIs/Data Structures
Core structures are `usb_function`, `usb_configuration`, `usb_composite_driver`, `usb_composite_dev`, OS descriptor structures, function driver/instance types, and overwrite options. APIs add functions/configurations, allocate string IDs, register composite/function drivers, handle setup/suspend/resume/reset/disconnect, manage delayed status, and get function instances.

## Control Flow
A composite driver probes, binds shared resources, adds configurations, and each configuration binds functions. Setup requests are routed to standard composite handling, configuration handlers, or function handlers. Functions manage altsettings, endpoints, disable paths, suspend/resume, and optional delayed status completion.

## Dependencies
It depends on gadget, Chapter 9 descriptors, WebUSB, configfs, module, list, spinlock, and string infrastructure.

## Integration Points
Mass storage, HID, CDC, FunctionFS, configfs gadgets, WebUSB, and OS descriptor support use this as the primary gadget composition layer.

## Risks
Descriptor IDs, endpoint autoconfiguration, delayed status accounting, deactivation counts, and configfs/function lifetimes are sensitive. Function callbacks must not violate ep0 control sequencing.

## Test/Build Signals
Signals include gadget composite builds, configfs gadget creation, enumeration at multiple speeds, setup request routing, suspend/resume, and function bind/unbind tests.
