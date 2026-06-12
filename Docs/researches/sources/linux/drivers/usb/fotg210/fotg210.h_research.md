# Research: sources/linux/drivers/usb/fotg210/fotg210.h

## Purpose

`fotg210.h` is the shared internal header for the Faraday FOTG210 USB OTG controller family. It defines the parent controller object used by both host and gadget sides, the platform-specific Gemini port selector, VBUS control hook, and conditional prototypes or stubs for host-controller and device-controller subdrivers.

## Important APIs and Data Structures

`enum gemini_port` identifies Gemini SoC port wiring with `GEMINI_PORT_NONE`, `GEMINI_PORT_0`, and `GEMINI_PORT_1`. The enum is stored in the shared controller object and likely drives platform-specific VBUS or mux behavior in the parent implementation outside this file.

`struct fotg210` is the shared integration object. It contains:

- `struct device *dev` for logging, resources, and device-tree access.
- `struct resource *res` for the MMIO resource range.
- `void __iomem *base` for the mapped controller register base.
- `struct clk *pclk` for the peripheral clock.
- `struct regmap *map` for SoC or syscon register access.
- `enum gemini_port port` for platform-specific port selection.

`fotg210_vbus(struct fotg210 *fotg, bool enable)` is declared as the shared VBUS control hook used by the gadget side.

Host-side functions are declared when `CONFIG_USB_FOTG210_HCD` is enabled: `fotg210_hcd_probe()`, `fotg210_hcd_remove()`, `fotg210_hcd_init()`, and `fotg210_hcd_cleanup()`. When host support is disabled, inline stubs return success or do nothing.

Device-side functions are declared when `CONFIG_USB_FOTG210_UDC` is enabled: `fotg210_udc_probe()` and `fotg210_udc_remove()`. When device support is disabled, inline stubs return success.

## Control Flow

The header does not implement runtime control flow, but it controls how the parent driver can call optional subdrivers. A parent platform driver can unconditionally call the probe/remove hooks for host or UDC mode and receive no-op success when the relevant Kconfig option is disabled. This simplifies parent code because feature availability is hidden behind compile-time stubs.

The expected initialization flow is that a parent driver maps the FOTG210 MMIO resource, prepares clocks/regmap/port information in `struct fotg210`, then calls `fotg210_hcd_probe()` and/or `fotg210_udc_probe()` depending on build configuration and role policy. Removal reverses this by calling the corresponding remove hooks.

For gadget VBUS events, UDC code calls `fotg210_vbus()` through the shared object. That call crosses from gadget-core logic into parent/platform logic, allowing board-specific VBUS enable/disable behavior without placing it in the UDC implementation.

## Dependencies

This header assumes kernel types such as `struct device`, `struct resource`, `struct clk`, `struct regmap`, `struct platform_device`, and `bool` are available through including C files or prior headers. It is not standalone in the strict C sense.

It depends on Kconfig symbols `CONFIG_USB_FOTG210_HCD` and `CONFIG_USB_FOTG210_UDC` to choose real prototypes versus no-op stubs. Those symbols connect this shared header to the build system and to the host/device implementation files.

## Integration Points

The host implementation `fotg210-hcd.c` consumes `struct fotg210` for base registers, resource metadata, parent device, clock pointer, and back-reference storage in `struct fotg210_hcd`. The UDC implementation `fotg210-udc.c` consumes the same object for the MMIO base, parent device linkage, and VBUS control.

The parent FOTG210 platform driver, not included in this work item, is the primary owner of `struct fotg210`. It is responsible for populating the fields before passing the object to the HCD or UDC probe functions.

The stubs are also integration points: other code can build without conditional call sites. If host or UDC support is disabled, calls silently succeed, so parent code must not infer that hardware was actually registered solely from a zero return when a subdriver may be compiled out.

## Risks

The inline stubs return success for disabled subdrivers. This is convenient but can hide missing functionality from parent code or logs. If a board requires host or gadget support but the option is disabled, a parent driver may continue without registering the expected USB role.

The header exposes shared MMIO base ownership without enforcing role coordination. Host and UDC probes both accept the same `struct fotg210`; the parent driver must ensure that simultaneous role activation does not conflict on shared registers and interrupts.

Type declarations are not included directly, so include ordering matters. Current users likely include enough Linux headers before `fotg210.h`, but moving this header into a different include context may expose missing forward declarations.

The `gemini_port` and `regmap` fields imply platform-specific behavior outside the visible files. Changes to VBUS, port muxing, or clocking need review of the parent implementation before modifying this interface.

## Test and Build Signals

Build signals include successful compilation with host-only, gadget-only, both-enabled, and both-disabled configurations. The stub paths should allow the parent driver to build even when either subdriver is omitted.

Runtime signals for real host support include successful `fotg210_hcd_probe()` registration with usbcore. Runtime signals for real gadget support include successful `fotg210_udc_probe()` registration with the gadget core. VBUS behavior should be validated through gadget `.vbus_session` and PHY-notifier paths that call `fotg210_vbus()`.
