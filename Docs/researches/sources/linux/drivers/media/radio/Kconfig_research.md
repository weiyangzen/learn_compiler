# Research: sources/linux/drivers/media/radio/Kconfig

## Purpose
This Kconfig file declares radio adapter support and the selectable AM/FM radio receiver/transmitter drivers under `drivers/media/radio`.

## Important APIs/data structures
The main menu symbol is `RADIO_ADAPTERS`, gated by `VIDEO_DEV` and `MEDIA_RADIO_SUPPORT`. Listed symbols include USB, PCI, I2C, ISA, and helper drivers such as `USB_DSBR`, `USB_KEENE`, `USB_MA901`, `RADIO_MAXIRADIO`, `RADIO_TEA575X`, `V4L_RADIO_ISA_DRIVERS`, `RADIO_AZTECH`, `RADIO_CADET`, `RADIO_GEMTEK`, and others outside this work item.

## Control flow
The file controls which radio drivers become build candidates. `if RADIO_ADAPTERS` scopes most options. The ISA submenu enables legacy ISA selections and per-driver port defaults. Some options select helper modules such as `RADIO_ISA`, `RADIO_TEA575X`, `RADIO_TEF6862`, or `RADIO_SAA7706H`.

## Dependencies
Dependencies include subsystem buses and features: USB, PCI, I2C, ISA or `COMPILE_TEST`, `HAS_IOPORT`, MFD and sound components for some drivers. This subset’s listed C files are mostly gated by USB, PCI, or ISA/HAS_IOPORT symbols.

## Integration points
The local Makefile consumes the symbols to build object files. Kconfig also sources nested `si470x` and `si4713` Kconfig files for subdirectories.

## Risks
Legacy ISA drivers require explicit or probed I/O ports and can be unsafe to probe on wrong hardware. Helper selections must stay aligned with source dependencies; for example ISA board drivers rely on `RADIO_ISA`, while Maxi Radio relies on `RADIO_TEA575X`.

## Test/build signals
Menuconfig should expose options when dependencies are met. Build verification comes from setting each symbol to `m` or `y` and confirming the corresponding Makefile object is compiled.
