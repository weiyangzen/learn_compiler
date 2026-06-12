# Research: sources/linux/drivers/net/wireless/broadcom/b43/sdio.c

## Purpose
`sdio.c` is the SDIO bus glue that lets b43 use an SDIO-hosted Sonics Silicon Backplane. It registers an SDIO driver, parses chip identity tuples, enables the SDIO function, registers the SSB SDIO bus, and adapts SDIO IRQs to b43 device interrupt handlers.

## Important APIs/Data Structures
- `struct b43_sdio_quirk` maps vendor/device IDs to SSB SDIO quirk flags.
- `b43_sdio_quirks` currently applies `SSB_QUIRK_SDIO_READ_AFTER_WRITE32` to Broadcom `0x14E4:0x4318`.
- `b43_sdio_get_quirks()` performs a simple lookup over the quirk table.
- `b43_sdio_interrupt_dispatcher()` adapts `sdio_claim_irq()` callbacks to the stored b43 handler.
- Public functions are `b43_sdio_request_irq()`, `b43_sdio_free_irq()`, `b43_sdio_init()`, and `b43_sdio_exit()`.
- Static driver objects include `b43_sdio_ids` and `b43_sdio_driver`.

## Control Flow
Probe walks SDIO tuples looking for vendor/device chip ID data under tuple code `0x80` and subtype `HNBU_CHIPID`. If a chip ID is found, it claims the host, sets a 64-byte block size, enables the function, allocates `struct b43_sdio`, registers the SSB SDIO bus with quirks, and stores drvdata. Error paths unwind host claims, function enablement, and allocation.

Remove unregisters the SSB bus, disables the SDIO function under host claim, frees the b43 SDIO wrapper, and clears drvdata.

IRQ request stores the b43 device and handler in drvdata, claims the SDIO IRQ with `b43_sdio_interrupt_dispatcher()`, and releases the host. The dispatcher ignores interrupts before `B43_STAT_STARTED`, releases the SDIO host while running the b43 handler, then reclaims it before returning.

## Dependencies
- Kernel SDIO/MMC headers provide `struct sdio_func`, tuple walking, ID matching, host claim, function enable/disable, IRQ claim/release, and driver registration.
- SSB APIs provide `struct ssb_bus` and `ssb_bus_sdiobus_register()/ssb_bus_unregister()`.
- `b43.h` supplies device state and status checks.
- `sdio.h` supplies `struct b43_sdio` and public prototypes.

## Integration Points
- b43 module init/exit calls `b43_sdio_init()` and `b43_sdio_exit()` when SDIO support is enabled.
- b43 interrupt setup calls `b43_sdio_request_irq()` and `b43_sdio_free_irq()` for SDIO-backed devices.
- SSB registration is the bridge that exposes the SDIO-hosted wireless core to normal b43 device discovery.

## Risks
- Tuple parsing assumes subtype data size and layout; malformed tuples must not be trusted beyond checked sizes.
- The IRQ dispatcher releases the SDIO host before calling into b43. Handler code must tolerate that host ownership boundary.
- Probe sets drvdata after successful SSB registration. IRQ paths assume drvdata is present only after probe success.
- Error-path ordering is important to avoid leaving the SDIO function enabled or the host claimed.

## Test/Build Signals
- Compilation with `CONFIG_B43_SDIO` validates SDIO, SSB, and b43 integration symbols.
- Probe logs chip ID discovery and errors for block-size, enable, allocation, or SSB registration failures.
- Runtime signals include successful SDIO driver binding for the listed IDs, correct interrupt delivery after `B43_STAT_STARTED`, and clean remove/unload without leaked drvdata or enabled functions.
