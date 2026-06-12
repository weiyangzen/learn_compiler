# Research: sources/linux/include/linux/platform_data/video-pxafb.h

## Purpose
Defines PXA framebuffer platform data, including LCD timing, pixel format, GPIO hooks, and smart-panel callbacks.

## Important APIs and Data Structures
- Data structures: `struct pxafb_mode_info`, `struct pxafb_mach_info`.
- Macros/constants: `LCD_CONN_TYPE`, `LCD_CONN_WIDTH`, `LCD_TYPE_MASK`, `LCD_TYPE_UNKNOWN`, `LCD_TYPE_MONO_STN`, `LCD_TYPE_MONO_DSTN`, `LCD_TYPE_COLOR_STN`, `LCD_TYPE_COLOR_DSTN`, `LCD_TYPE_COLOR_TFT`, `LCD_TYPE_SMART_PANEL`, `LCD_TYPE_MAX`, `LCD_MONO_STN_4BPP`, `LCD_MONO_STN_8BPP`, `LCD_MONO_DSTN_8BPP`. These are primarily constant/helper macro, mode/type selector values used by callers and consumers.
- Functions/prototypes: `pxa_set_fb_info()`, `pxafb_smart_queue()`, `pxafb_smart_flush()`.
- Callback hooks carried in data structures include `pxafb_backlight_power()`, `pxafb_lcd_power()`, `smart_update()`.
- `struct pxafb_mode_info` notable fields include `pixclock`, `xres`, `yres`, `bpp`, `hsync_len`, `left_margin`, `right_margin`, `vsync_len`; these are the fields most likely to define the driver contract.
- `struct pxafb_mach_info` notable fields include `modes`, `num_modes`, `lcd_conn`, `video_mem_size`, `lccr0`, `lccr3`, `lccr4`, `pxafb_backlight_power() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/fb.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_FB_PXA_SMARTPANEL`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/video-pxafb.h` is included by legacy board files, platform-device setup code, or the matching video/display driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
