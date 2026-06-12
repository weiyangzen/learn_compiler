# Research: sources/linux/drivers/usb/fotg210/Makefile

## Purpose
This Makefile defines how the Faraday FOTG210 dual-role controller driver is linked from its core, host, and peripheral components.

## Important APIs/Data Structures
- `obj-$(CONFIG_USB_FOTG210) += fotg210.o` builds the aggregate driver object.
- `fotg210-y := fotg210-core.o` always includes the central probe/dispatch code when the parent option is enabled.
- `fotg210-$(CONFIG_USB_FOTG210_HCD) += fotg210-hcd.o` conditionally includes host support.
- `fotg210-$(CONFIG_USB_FOTG210_UDC) += fotg210-udc.o` conditionally includes gadget support.

## Control Flow
Kbuild combines the selected component objects into the single `fotg210` built-in or module object according to the parent tristate and suboption booleans.

## Dependencies
The file depends on Kbuild composite-object syntax and the FOTG210 Kconfig symbols.

## Integration Points
- Connects `Kconfig` choices to the central core file and role-specific implementation files.
- Ensures `fotg210-core.c` can call HCD/UDC probe/remove/init/cleanup functions only when the corresponding config symbols include those objects.

## Risks
- If Kconfig allows a role path that is not linked, `fotg210-core.c` references can fail to build unless guarded in headers or by config.
- Adding new role support or shared helpers requires updating this composite object list.

## Test/Build Signals
- Build signals are successful linkage for host-only, peripheral-only, and combined configurations.
- Runtime signal is that a single `fotg210` driver registers and dispatches to the selected role implementation.
