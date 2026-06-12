# Research: sources/linux/drivers/media/rc/Kconfig

## Purpose
This Kconfig file defines the media remote-control subsystem options, including rc-core, LIRC, raw protocol decoders, and many standalone IR/RF receiver/transmitter drivers.

## Important APIs/Data Structures
The central symbol is `RC_CORE`, gated by `INPUT`. Submenus define `BPF_LIRC_MODE2`, `LIRC`, `RC_DECODERS`, and `RC_DEVICES`. Driver symbols in this subset include `IR_ENE`, `IR_FINTEK`, `IR_GPIO_CIR`, `IR_GPIO_TX`, `IR_IGORPLUGUSB`, `IR_IGUANA`, `RC_ATI_REMOTE`, and the sourced `img-ir/Kconfig`.

## Control Flow
There is no runtime flow. Build availability flows from menu selection and dependencies: raw BPF support requires `BPF_SYSCALL`, built-in `RC_CORE`, and `LIRC`; GPIO drivers require OF/GPIOLIB or compile testing; PNP LPC devices require PNP or compile testing and I/O port support; several transmitters require LIRC.

## Dependencies
The file depends on input, USB, PNP, OF, GPIOLIB, HAS_IOPORT, BPF, LIRC, and architecture-specific symbols for some devices.

## Integration Points
The symbols are consumed by `drivers/media/rc/Makefile` to build rc-core, decoders, keymaps, and individual device drivers. `source "drivers/media/rc/keymaps/Kconfig"` and `source "drivers/media/rc/img-ir/Kconfig"` include subordinate menus.

## Risks
Incorrect dependencies can expose drivers that cannot compile on certain architectures, especially I/O-port, BPF, or timing-sensitive transmitter paths.

## Test/Build Signals
Build signals are successful `allmodconfig` or targeted config builds, with expected module names matching help text and Makefile object names.
