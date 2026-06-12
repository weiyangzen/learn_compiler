# Research: sources/linux/drivers/usb/gadget/function/Makefile

## Purpose
This Makefile maps USB gadget function Kconfig symbols to the function driver objects that implement them. It also sets include paths needed by function drivers for shared gadget and UDC headers.

## Important APIs and Data Structures
- `ccflags-y` adds `drivers/usb/gadget/` and `drivers/usb/gadget/udc/` to the compiler include path.
- Composite object variables such as `usb_f_acm-y`, `usb_f_ecm-y`, `usb_f_eem-y`, `usb_f_rndis-y`, and `usb_f_uvc-y` define which object files are linked into each function module/built-in object.
- `obj-$(CONFIG_...) += ...` lines connect Kconfig selections to build output.
- Shared utility objects include `u_serial.o`, `u_ether.o`, `u_audio.o`, and UVC support objects.

## Control Flow
- Kbuild evaluates selected `CONFIG_USB_*` symbols and includes matching function composite objects.
- Multi-object functions are linked from their `*-y` object lists; for example RNDIS includes `f_rndis.o rndis.o`, mass storage includes storage common code, and UVC conditionally adds trace support when tracing is enabled.

## Dependencies
- Depends on Kbuild and Kconfig symbols from the USB gadget subsystem.
- Function source files depend on headers found through the two include paths set here.
- Several function drivers depend on shared helper objects being enabled, such as ACM on `CONFIG_USB_U_SERIAL` and ECM/EEM on `CONFIG_USB_U_ETHER`.

## Integration Points
- Determines whether files like `f_acm.c`, `f_ecm.c`, and `f_eem.c` are compiled into available USB function drivers.
- The resulting objects register function instances through macros such as `DECLARE_USB_FUNCTION_INIT()`, making them available to configfs and legacy composite drivers.
- Build selections here directly affect which names can be passed to configfs `functions/FUNC.INSTANCE`.

## Risks
- Missing shared utility selections can produce unresolved symbol or unavailable-function behavior depending on Kconfig dependencies.
- Adding a function source without a matching `obj-$(CONFIG_...)` entry means it will not be built or registered.
- Include path changes can hide header dependency problems because drivers can include local gadget headers without explicit relative paths.

## Test/Build Signals
- Build with individual configs such as `CONFIG_USB_F_ACM`, `CONFIG_USB_F_ECM`, and `CONFIG_USB_F_EEM`, both built-in and module where supported.
- Verify generated objects/modules include expected function registration symbols and that configfs exposes only functions enabled by Kconfig.
- For UVC, test both tracing-enabled and tracing-disabled builds to cover the conditional `uvc_trace.o` path.
