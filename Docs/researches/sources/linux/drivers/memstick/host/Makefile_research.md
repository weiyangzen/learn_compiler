# Research: sources/linux/drivers/memstick/host/Makefile

## Purpose
This Makefile maps MemoryStick host-controller Kconfig symbols to their driver object files.

## Important APIs and Data Structures
- `obj-$(CONFIG_MEMSTICK_TIFM_MS) += tifm_ms.o`
- `obj-$(CONFIG_MEMSTICK_JMICRON_38X) += jmb38x_ms.o`
- `obj-$(CONFIG_MEMSTICK_R592) += r592.o`
- `obj-$(CONFIG_MEMSTICK_REALTEK_USB) += rtsx_usb_ms.o`

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment. If the symbol is `y`, the object is linked built-in; if `m`, it becomes a module; if unset, the object is omitted.

## Dependencies
- Depends on symbols defined in `sources/linux/drivers/memstick/host/Kconfig`.
- Each object depends on the corresponding C file in this directory and on memstick host/core headers available to the kernel build.

## Integration Points
- Connects Kconfig host selections to compiled driver modules.
- The resulting host drivers register with their parent buses or frameworks: TIFM, PCI, or platform/Realtek USB.
- Provides the host side used by memstick card drivers to submit TPC requests.

## Risks
- Symbol/object mismatches would silently omit a configured driver or build the wrong object.
- The Realtek object name differs from the module name stated in Kconfig help, which can confuse manual module loading expectations.

## Test and Build Signals
- Enabling each MemoryStick host Kconfig option should add the expected object to the build.
- `make M=drivers/memstick/host` in a configured tree is the targeted build signal for these mappings.
