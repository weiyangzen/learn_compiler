# Research: sources/linux/drivers/usb/gadget/functions.c

## Purpose
This file provides the registry for USB composite function drivers. It lets composite gadgets obtain function instances by name, instantiate functions from those instances, release them, and register or unregister function driver providers.

## Important APIs and Data Structures
Exported APIs are `usb_get_function_instance()`, `usb_get_function()`, `usb_put_function_instance()`, `usb_put_function()`, `usb_function_register()`, and `usb_function_unregister()`. Internal state is `func_list`, protected by `func_lock`, containing `struct usb_function_driver` entries.

## Control Flow
`usb_get_function_instance()` first searches the registered function list. If no driver is found, it requests module autoloading with alias `usbfunc:<name>` and retries. A successful lookup takes the provider module reference, calls `alloc_inst()`, and stores the driver pointer in the instance. `usb_get_function()` calls the driver's `alloc_func()` and back-links the function to its instance. Put APIs call the driver-specific free hooks and release module references. Register rejects duplicate names.

## Dependencies
The file depends on Linux module reference counting, module autoloading, list and mutex APIs, error pointers, and the USB composite function interfaces.

## Integration Points
Legacy gadget drivers in this work item call these APIs to acquire functions such as `acm`, `mass_storage`, `uac2`, `ecm`, `rndis`, `ffs`, `midi`, and `hid`. Configfs-based gadgets use the same registry to compose dynamic gadget configurations.

## Risks
Function providers must register unique names and provide valid allocation/free callbacks. Module reference management depends on pairing `usb_get_function_instance()` with `usb_put_function_instance()`. `usb_put_function()` does not release the function instance; callers must release both when appropriate.

## Test and Build Signals
Build signals include exported symbol resolution for composite gadget modules. Runtime signals include successful module autoload for `usbfunc:<name>`, duplicate registration returning `-EEXIST`, and no leaked module references after gadget unbind.
