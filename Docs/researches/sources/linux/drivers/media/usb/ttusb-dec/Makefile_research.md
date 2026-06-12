# Research: sources/linux/drivers/media/usb/ttusb-dec/Makefile

## Purpose
Kbuild rules for the TTUSB DEC driver and its companion frontend implementation.

## Important APIs/Data Structures
- `obj-$(CONFIG_DVB_TTUSB_DEC) += ttusb_dec.o ttusbdecfe.o` builds both the USB transport/controller and frontend shim when enabled.

## Control Flow
No runtime flow exists. Kbuild compiles both translation units under the same configuration symbol.

## Dependencies
Depends on `CONFIG_DVB_TTUSB_DEC`. Cross-object APIs are declared in `ttusbdecfe.h` and used by `ttusb_dec.c` during frontend attachment.

## Integration Points
Defines the module/build boundary for DEC support. The frontend shim is inseparable from the USB controller in this directory.

## Risks
Removing either object breaks attach/link behavior: `ttusb_dec.c` needs `ttusbdecfe_*_attach`, while `ttusbdecfe.c` depends on callbacks supplied by the DEC controller configuration.

## Test/Build Signals
Subtree builds should compile `ttusb_dec.o` and `ttusbdecfe.o` together. Unresolved `ttusbdecfe_dvbt_attach` or `ttusbdecfe_dvbs_attach` signals Makefile drift.
