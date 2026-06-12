# Research: sources/linux/drivers/rapidio/Kconfig

## Purpose
This Kconfig file defines the top-level RapidIO subsystem configuration menu. It enables the core RapidIO bus and infrastructure, includes device and switch submenus, and exposes feature toggles for discovery timing, port enable behavior, DMAEngine integration, debugging, basic enumeration, channelized messaging, and the mport character device.

## Important APIs and Data Structures
- `HAVE_RAPIDIO` is a hidden boolean used by architectures or platforms to advertise native RapidIO support.
- `RAPIDIO` is the main tristate that gates the subsystem and depends on `HAVE_RAPIDIO || PCI`.
- `RAPIDIO_DISC_TIMEOUT` is an integer discovery timeout with default 30 seconds.
- `RAPIDIO_ENABLE_RX_TX_PORTS` controls whether input and output ports are enabled for traffic beyond maintenance transfers.
- `RAPIDIO_DMA_ENGINE` selects `DMA_ENGINE` and depends on `DMADEVICES`.
- `RAPIDIO_DEBUG` enables debug logging through `-DDEBUG` in the Makefile.
- `RAPIDIO_ENUM_BASIC`, `RAPIDIO_CHMAN`, and `RAPIDIO_MPORT_CDEV` build optional enumeration, channelized messaging, and user-space mport support.

## Control Flow
Configuration begins with `menuconfig RAPIDIO`. If selected, the file sources `drivers/rapidio/devices/Kconfig`, then declares core options. It also opens a `RapidIO Switch drivers` submenu, gated by `RAPIDIO`, and sources `drivers/rapidio/switches/Kconfig`. The ordering means device-level controller options appear near the top of the RapidIO menu, while switch drivers are grouped separately.

## Dependencies
This Kconfig depends on PCI or platform-provided `HAVE_RAPIDIO` for the main subsystem. DMA support depends on both RapidIO and generic DMA device support. The switch and device Kconfig fragments are dependencies by inclusion and must remain available at the referenced paths.

## Integration Points
The symbols defined here are consumed by `drivers/rapidio/Makefile`, `drivers/rapidio/devices/Makefile`, and source files guarded by `CONFIG_RAPIDIO_DMA_ENGINE`, `CONFIG_RAPIDIO_DEBUG`, `CONFIG_RAPIDIO_MPORT_CDEV`, and related options. `RAPIDIO_MPORT_CDEV` exposes the `/dev` mport control path implemented by `rio_mport_cdev.c`; `RAPIDIO_DMA_ENGINE` enables DMA paths in both the generic cdev and Tsi721 support.

## Risks
- The help text for `RAPIDIO_DMA_ENGINE` contains a typo in "frameork", but it does not affect build behavior.
- `RAPIDIO` can be selected on PCI systems even without a specific controller driver, so users may build core infrastructure without usable hardware.
- Debug selection is broad and affects the whole RapidIO subtree through compile flags.
- Enabling RX/TX ports changes fabric behavior and may conflict with deployments that expect ports disabled except for maintenance.

## Test and Build Signals
Configuration tests should verify that `RAPIDIO=n` excludes the subtree, `RAPIDIO=m/y` builds `rapidio.o`, `RAPIDIO_DMA_ENGINE=y` selects DMAEngine, and optional modules appear according to `RAPIDIO_ENUM_BASIC`, `RAPIDIO_CHMAN`, and `RAPIDIO_MPORT_CDEV`. Menu tests should confirm that the device and switch Kconfig files are reachable and that debug builds define `DEBUG` for RapidIO sources.
