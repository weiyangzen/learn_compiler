# Research: sources/linux/drivers/usb/gadget/Kconfig

## Purpose

`drivers/usb/gadget/Kconfig` defines the configuration menu for Linux USB gadget support. It enables the gadget subsystem, debugging options, shared composite/function support symbols, configfs-controlled gadget functions, and legacy gadget-driver configuration includes. It also sources the UDC-controller Kconfig tree, which is where low-level device-controller drivers such as FOTG210 UDC are selected.

## Important APIs and Data Structures

This is a Kconfig file, so its main "APIs" are configuration symbols rather than C functions.

The top-level symbol is `USB_GADGET`, a tristate menuconfig that selects `USB_COMMON` and `NLS`. It gates the rest of the file through `if USB_GADGET`.

Debug and tuning symbols include `USB_GADGET_DEBUG`, `USB_GADGET_VERBOSE`, `USB_GADGET_DEBUG_FILES`, `USB_GADGET_DEBUG_FS`, `USB_GADGET_VBUS_DRAW`, `USB_GADGET_STORAGE_NUM_BUFFERS`, and `U_SERIAL_CONSOLE`.

The file sources `drivers/usb/gadget/udc/Kconfig` for low-level peripheral-controller drivers before defining gadget function symbols. This include is the integration point for hardware drivers.

Shared library/function symbols include `USB_LIBCOMPOSITE`, `USB_F_ACM`, `USB_F_SS_LB`, `USB_U_SERIAL`, `USB_U_ETHER`, `USB_U_AUDIO`, `USB_F_SERIAL`, `USB_F_OBEX`, `USB_F_NCM`, `USB_F_ECM`, `USB_F_PHONET`, `USB_F_EEM`, `USB_F_SUBSET`, `USB_F_RNDIS`, `USB_F_MASS_STORAGE`, `USB_F_FS`, `USB_F_UAC1`, `USB_F_UAC1_LEGACY`, `USB_F_UAC2`, `USB_F_UVC`, `USB_F_MIDI`, `USB_F_MIDI2`, `USB_F_HID`, `USB_F_PRINTER`, and `USB_F_TCM`.

The main user-facing composition symbol is `USB_CONFIGFS`. It selects `USB_LIBCOMPOSITE` and enables userspace-defined composite gadgets through configfs. Its child symbols select individual functions such as serial, ACM, OBEX, NCM, ECM, ECM subset, RNDIS, EEM, Phonet, mass storage, loopback/source-sink, FunctionFS, UAC1, UAC1 legacy, UAC2, MIDI, MIDI2, HID, UVC, printer, and TCM.

The file ends by sourcing `drivers/usb/gadget/legacy/Kconfig`.

## Control Flow

Configuration flow starts with `USB_GADGET`. If it is disabled, none of the subordinate gadget configuration options in this file are visible or effective. If enabled, users or defconfigs can choose debugging, power draw, storage buffer count, serial console support, one or more UDC drivers from the sourced UDC Kconfig, and one or more gadget-function paths.

`USB_LIBCOMPOSITE` is not prompted directly. It is selected by `USB_CONFIGFS` and by some configfs function symbols. Once enabled, the Makefile builds `libcomposite.o`, and function-specific objects under `function/` are selected by their `USB_F_*` symbols.

Configfs child options are boolean controls under `USB_CONFIGFS`. They mostly select lower-level function symbols and any subsystem dependencies needed by the function. For example network functions depend on `NET` and select `USB_U_ETHER`; audio functions depend on `SND` and select ALSA helpers; MIDI2 selects `SND_UMP` and `SND_UMP_LEGACY_RAWMIDI`; UVC depends on video support and selects videobuf helpers through this Kconfig.

After configfs options, legacy gadget drivers are delegated to `drivers/usb/gadget/legacy/Kconfig`. This separates modern configfs composition from preconfigured legacy gadget modules while keeping them under the same top-level gadget menu.

## Dependencies

The top-level gadget subsystem selects `USB_COMMON` and `NLS`. Debug options depend on `DEBUG_KERNEL`, `PROC_FS`, or `DEBUG_FS` depending on the output path. Serial console support depends on `USB_U_SERIAL`. Function-specific options depend on subsystems such as `TTY`, `NET`, `PHONET`, `BLOCK`, `SND`, `VIDEO_DEV`, and `TARGET_CORE`.

The file depends structurally on two sourced Kconfig files: `drivers/usb/gadget/udc/Kconfig` and `drivers/usb/gadget/legacy/Kconfig`. Those files define low-level UDC hardware drivers and legacy gadget modules, respectively.

The file is paired with `drivers/usb/gadget/Makefile`, which consumes the selected symbols to build `libcomposite.o` and descend into `udc/`, `function/`, and `legacy/`.

## Integration Points

For FOTG210, the key integration point is the `source "drivers/usb/gadget/udc/Kconfig"` line. The FOTG210 UDC configuration symbol is expected to live in that sourced tree, not directly in this file. Once enabled there, `fotg210-udc.c` can build and register a UDC that this gadget subsystem can use.

For function composition, `USB_CONFIGFS` and its child symbols integrate with configfs userspace. They select function implementations that are built under `drivers/usb/gadget/function/` and linked through libcomposite.

Legacy gadget integration is delegated to the legacy Kconfig include. Users choosing a legacy gadget driver bypass some configfs composition steps but still require `USB_GADGET` and a compatible UDC driver.

## Risks

Kconfig `select` can force-enable dependencies without exposing all dependency constraints. Adding new selects here can create invalid build combinations if selected code has hidden requirements. Function symbols should keep explicit `depends on` clauses for external subsystems they require.

The UVC configfs option contains duplicate `depends on VIDEO_DEV` lines. This is harmless but indicates maintenance noise and can obscure real dependency changes.

`USB_GADGET_DEBUG` and `USB_GADGET_VERBOSE` warn that enabling them can alter timing and create or hide failures. This is especially relevant for controller drivers such as FOTG210 that are timing- and interrupt-sensitive.

The top-level help says gadget support does not depend on host-side `CONFIG_USB`. Developers may accidentally add host-side dependencies when modifying gadget code, which would break peripheral-only builds.

Because this file only defines configuration policy, build success depends on consistency with Makefiles and sourced Kconfig files. A symbol selected here must correspond to object rules elsewhere.

## Test and Build Signals

Configuration tests should exercise `USB_GADGET` as built-in and module, configfs-only builds, legacy gadget builds, and function combinations across serial, network, storage, audio, MIDI, HID, UVC, printer, and TCM where dependencies are present.

Build signals include `libcomposite.o` building when `USB_LIBCOMPOSITE` is selected, descent into `udc/ function/ legacy/` when `USB_GADGET` is enabled, and no unmet dependency warnings from `make oldconfig`, `allmodconfig`, or targeted defconfigs.

Runtime signals depend on selected UDC and function drivers. For FOTG210 UDC specifically, a useful signal is that enabling its UDC symbol from the sourced UDC Kconfig plus a gadget function from this file results in a registered UDC and a bindable gadget.
