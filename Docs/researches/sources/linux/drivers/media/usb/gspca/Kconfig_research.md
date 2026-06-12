# Research: sources/linux/drivers/media/usb/gspca/Kconfig

## Purpose
`Kconfig` defines the configuration menu for GSPCA-based USB webcam support and its many chip-specific subdrivers. It controls whether the common GSPCA framework and individual camera modules are built into the kernel, built as modules, or omitted.

## Important APIs/Data Structures
- `menuconfig USB_GSPCA` is the top-level tristate for GSPCA webcams.
- The top-level entry depends on `VIDEO_DEV` and `INPUT || INPUT=n`, and selects `VIDEOBUF2_VMALLOC`.
- The subdriver block is guarded by `if USB_GSPCA && VIDEO_DEV`.
- Individual tristates include the files in this work item: `USB_GSPCA_BENQ`, `USB_GSPCA_CONEX`, and `USB_GSPCA_CPIA1`.
- The file also sources nested Kconfig files for `gl860`, `m5602`, and `stv06xx`.

## Control Flow
Kconfig evaluation first determines whether `USB_GSPCA` is available. If enabled, the nested block exposes each subdriver option. Selecting a subdriver creates the `CONFIG_USB_GSPCA_*` symbol consumed by `Makefile` to build the corresponding module object. Help text documents the module names exposed to users and packagers.

## Dependencies
- Media core symbol `VIDEO_DEV`.
- Optional input subsystem support as expressed by `INPUT || INPUT=n`.
- Videobuf2 vmalloc is selected for the common GSPCA core.
- Nested Kconfig files for GSPCA subfamilies are integrated through `source`.

## Integration Points
This file is paired directly with `sources/linux/drivers/media/usb/gspca/Makefile`: each `CONFIG_USB_GSPCA_*` symbol maps to an `obj-*` rule and a module object list. The listed Benq, Conexant, and CPiA1 source files are enabled by `USB_GSPCA_BENQ`, `USB_GSPCA_CONEX`, and `USB_GSPCA_CPIA1`.

## Risks
- Any Kconfig symbol added here must also be reflected in the Makefile, or the option will not build anything.
- Help text module names must match generated module names to avoid user confusion.
- Dependencies are broad and repeated for each subdriver; missing a chip-specific dependency would only surface at compile time.
- Nested `source` paths must remain valid relative to the kernel Kconfig root.

## Test/Build Signals
- `menuconfig` should show GSPCA and the individual subdrivers only when `VIDEO_DEV` is available.
- Selecting `USB_GSPCA_BENQ`, `USB_GSPCA_CONEX`, or `USB_GSPCA_CPIA1` should cause the corresponding Makefile objects to build.
- Configuration tests should cover built-in and module forms of `USB_GSPCA`.
