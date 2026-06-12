# Research: sources/linux/drivers/media/pci/ddbridge/Kconfig

## Purpose
`ddbridge/Kconfig` defines configuration options for the Digital Devices PCIe bridge DVB driver and its default MSI behavior. It also selects the tuner/frontend/CAM helper modules commonly needed when media subdriver autoselection is enabled.

## Important APIs/Data Structures
- `config DVB_DDBRIDGE` is a tristate for Digital Devices bridge support.
- `config DVB_DDBRIDGE_MSIENABLE` is a bool controlling the default value for MSI enablement.
- The main config depends on `DVB_CORE`, `PCI`, and `I2C`.
- `select` entries pull in LNB, demodulator, tuner, MCI, and CAM support such as `DVB_CXD2099` when `MEDIA_SUBDRV_AUTOSELECT` is active.

## Control Flow
Kconfig has declarative dependency flow: enabling `DVB_DDBRIDGE` makes the driver eligible to build and can automatically select subdrivers. Enabling `DVB_DDBRIDGE_MSIENABLE` requires both `DVB_DDBRIDGE` and `PCI_MSI` and changes the default module behavior described in its help text.

## Dependencies
The file depends on kernel Kconfig symbols for DVB core, PCI, I2C, PCI MSI, media autoselection, DVB frontends, tuners, and CAM modules. The selected symbols must exist elsewhere in the media tree.

## Integration Points
`Makefile` consumes `CONFIG_DVB_DDBRIDGE` to build `ddbridge.o` and `ddbridge-dummy-fe.o`. `ddbridge-ci.c` benefits from the `DVB_CXD2099` select for Sony external CI support. Runtime module parameters in ddbridge code can override the MSI default referenced by `DVB_DDBRIDGE_MSIENABLE`.

## Risks
Over-selecting subdrivers can increase build size and dependencies when autoselect is enabled. Enabling MSI by default is documented as experimental and may trigger I2C errors with some SATA controllers. Missing a required select can cause runtime attach failures even when the bridge driver builds.

## Test/Build Signals
Build validation should cover `DVB_DDBRIDGE=m`, `=y`, and disabled cases, with `MEDIA_SUBDRV_AUTOSELECT` both enabled and disabled. Kconfig dependency tests should ensure MSI option visibility only with `PCI_MSI`. Runtime signal for the main option is successful ddbridge PCI probe and frontend/CI attachment on supported cards.
