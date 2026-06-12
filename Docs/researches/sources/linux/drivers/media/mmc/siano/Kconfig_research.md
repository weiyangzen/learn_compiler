# Research: sources/linux/drivers/media/mmc/siano/Kconfig

## Purpose
This Kconfig fragment defines the SDIO interface option for Siano SMS1xxx mobile digital TV devices.

## Important APIs/Data Structures
- `config SMS_SDIO_DRV` is a tristate option for Siano SMS1xxx SDIO support.
- It depends on `DVB_CORE`, `HAS_DMA`, and `MMC`.
- It selects `MEDIA_COMMON_OPTIONS` and `SMS_SIANO_MDTV`.

## Control Flow
There is no runtime control flow. The symbol controls whether the SDIO transport driver is built.

## Dependencies
- DVB core and DMA support are mandatory because the Siano core is a digital TV stack.
- MMC support is mandatory because this transport binds to SDIO functions.
- It depends on `!RC_CORE || RC_CORE`, effectively allowing either remote-control configuration state while preserving Kconfig relationships.

## Integration Points
- Selecting `SMS_SIANO_MDTV` links this transport with the common Siano core under `drivers/media/common/siano`.
- The corresponding Makefile builds `smssdio.o` when this symbol is enabled.

## Risks
- The help text is minimal, so board support and firmware requirements are not visible from this fragment.
- Dependency mismatches with common Siano code can surface as link errors if selected symbols change.

## Test/Build Signals
- Kconfig tests should verify the option appears only with DVB, DMA, and MMC support.
- Build as built-in and module to validate Siano common-code linkage and SDIO module metadata.
