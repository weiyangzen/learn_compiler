# Research: sources/linux/drivers/media/usb/gspca/stv06xx/Kconfig

## Purpose
This Kconfig fragment defines the `USB_STV06XX` build option for STV06XX-based USB cameras in the gspca driver family.

## Important APIs and Data Structures
The only symbol is `config USB_STV06XX`, a tristate option named "STV06XX USB Camera Driver". It depends on `USB_GSPCA` and documents that the module is named `gspca_stv06xx`.

## Control Flow
There is no runtime control flow. At configuration time, enabling this symbol controls whether the STV06xx object list in the companion Makefile is built into the kernel, built as a module, or omitted.

## Dependencies
The fragment depends on the parent gspca infrastructure through `depends on USB_GSPCA`.

## Integration Points
The symbol is consumed by `stv06xx/Makefile` as `obj-$(CONFIG_USB_STV06XX) += gspca_stv06xx.o`. It is expected to be sourced by the broader gspca/media Kconfig hierarchy.

## Risks
The dependency is minimal and does not express optional input-button support; that is handled by code-level `CONFIG_INPUT` checks. Any mismatch between the documented module name and Makefile target would confuse users, but in this snapshot they match.

## Test and Build Signals
Configuration tests should verify the option appears only when `USB_GSPCA` is available and that `m` builds `gspca_stv06xx.ko`. Kernel build logs should compile the bridge and all listed sensor objects when the option is enabled.
