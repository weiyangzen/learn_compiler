# Research: sources/linux/drivers/usb/gadget/legacy/Kconfig

## Purpose
This Kconfig file defines precomposed USB gadget configurations. Each option selects the composite framework and the function libraries required to build a fixed gadget module such as audio, Ethernet, FunctionFS, HID, webcam, or debugging gadgets.

## Important APIs and Data Structures
The important symbols include `USB_AUDIO`, `GADGET_UAC1`, `GADGET_UAC1_LEGACY`, `USB_ETH`, `USB_ETH_RNDIS`, `USB_ETH_EEM`, `USB_FUNCTIONFS`, `USB_FUNCTIONFS_ETH`, `USB_FUNCTIONFS_RNDIS`, `USB_FUNCTIONFS_GENERIC`, `USB_CDC_COMPOSITE`, `USB_G_ACM_MS`, `USB_G_HID`, `USB_G_DBGP`, `USB_G_DBGP_PRINTK`, `USB_G_DBGP_SERIAL`, and `USB_G_WEBCAM`. The file is declarative rather than defining C structures.

## Control Flow
Configuration flow is menu driven under "USB Gadget precomposed configurations". Selecting a gadget option pulls in `USB_LIBCOMPOSITE` or lower-level function dependencies via `select`, and conditional blocks expose sub-options such as UAC version, RNDIS/EEM support, FunctionFS compositions, or debug-port mode.

## Dependencies
The symbols depend on subsystems such as `SND`, `NET`, `TTY`, `BLOCK`, `VIDEO_DEV`, `TARGET_CORE`, `PHONET`, and `USB_OTG`. Many options select function drivers in `drivers/usb/gadget/function`.

## Integration Points
The symbols drive `legacy/Makefile` object selection and conditionally compile code paths in files such as `audio.c`, `ether.c`, `g_ffs.c`, and `dbgp.c`. They also determine which function instances can be obtained by legacy composite drivers.

## Risks
Because `select` bypasses dependency prompts, new dependencies in function drivers must be reflected here or builds can fail. Some options create host-compatibility-sensitive device personalities, especially RNDIS and CDC variants. Mutually dependent choices, such as FunctionFS generic versus Ethernet/RNDIS variants, affect runtime composition.

## Test and Build Signals
Build signals are successful `allyesconfig`, modular, and selected-gadget builds for each symbol. Runtime signals are module names described in help text, such as `g_audio`, `g_ether`, `g_ffs`, `g_hid`, `g_dbgp`, and `g_webcam`, enumerating with the expected functions.
