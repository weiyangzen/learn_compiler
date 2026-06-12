# Research: sources/linux/drivers/media/common/siano/Kconfig

## Purpose
`siano/Kconfig` defines configuration symbols for Siano Mobile Silicon digital TV common support, optional remote-control support, and optional debugfs support.

## Important APIs/Data Structures
- `SMS_SIANO_MDTV` is the common Siano media driver symbol.
- `SMS_SIANO_RC` enables remote-controller support for Siano devices.
- `SMS_SIANO_DEBUGFS` enables debugfs frontend-statistics dump support for `smsdvb`.

## Control Flow
There is no runtime flow. Kconfig selection determines which Siano common, DVB, IR, and debugfs objects are built.

## Dependencies
- `SMS_SIANO_MDTV` depends on `DVB_CORE`, `HAS_DMA`, compatible `RC_CORE`, and either USB or SDIO Siano transport support.
- `SMS_SIANO_RC` depends on the common driver, RC core, a Siano transport, and media common options.
- `SMS_SIANO_DEBUGFS` depends on the common driver, debugfs, and equal USB/SDIO driver configuration states.

## Integration Points
- The companion Makefile uses these symbols to add `smsmdtv.o`, `smsdvb.o`, optional `smsir.o`, and optional `smsdvb-debugfs.o`.
- USB and SDIO transport drivers must be enabled for the common symbol to be available.

## Risks
- The debugfs dependency `SMS_USB_DRV = SMS_SDIO_DRV` is restrictive and means debugfs is available only when both transport symbols have the same value.
- Default `y` for common and RC support can pull the driver into builds when dependencies are met.
- RC support is conditional on `RC_CORE`; no remote support is built without it.

## Test/Build Signals
- Build matrix should cover USB-only, SDIO-only, both, RC enabled/disabled, and debugfs enabled/disabled.
- Kconfig should prevent building common Siano objects without DVB core and DMA support.
- Optional object inclusion is verified through the Makefile.
