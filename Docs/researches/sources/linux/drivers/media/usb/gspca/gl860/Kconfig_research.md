# Research: sources/linux/drivers/media/usb/gspca/gl860/Kconfig

## Purpose
This Kconfig file declares the build option for the Genesys Logic GL860 gspca camera driver. It controls whether support for GL860-based USB cameras is built in, built as a module, or omitted.

## Important APIs/Data Structures
The central symbol is `CONFIG_USB_GL860`, declared as a tristate option with prompt `GL860 USB Camera Driver`. It depends on `VIDEO_DEV` and `USB_GSPCA`, which ensures the V4L2 device layer and gspca core are present before this subdriver can be selected.

## Control Flow
There is no runtime control flow. At kernel configuration time, selecting this symbol exposes the driver to Kbuild. When set to `m`, the help text documents that the resulting module is named `gspca_gl860`.

## Dependencies
The dependencies are purely build-time: V4L2 video device support and the gspca core. The associated source files additionally require the GL860 Makefile object list and include path, but those are not declared here.

## Integration Points
This symbol is consumed by `gl860/Makefile` through `obj-$(CONFIG_USB_GL860) += gspca_gl860.o`. It also participates in the broader media USB Kconfig hierarchy that includes gspca subdrivers.

## Risks
If dependencies are weakened, the driver could be offered without the core APIs it uses. If the module name in help diverges from the Makefile target, users and packaging scripts can be misled. No sensor-specific options are exposed here, so all supported GL860 sensors are built together.

## Test/Build Signals
Configuration tests should verify that the option appears only when `VIDEO_DEV` and `USB_GSPCA` are available. Build tests should check both built-in and module settings, especially that `CONFIG_USB_GL860=m` produces `gspca_gl860.ko`.
