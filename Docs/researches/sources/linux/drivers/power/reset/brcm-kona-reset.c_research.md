# Research: sources/linux/drivers/power/reset/brcm-kona-reset.c

## Purpose
Implements Broadcom Kona restart by writing to a memory-mapped watchdog/reset control block.

## Important APIs/Data Structures
Key functions are `kona_reset_handler`, `kona_reset_probe`, the `of_match` table, and built-in platform driver `bcm_kona_reset_driver`.

## Control Flow
Probe maps the platform resource and registers a managed restart sys-off handler. The handler writes the reset trigger sequence to the mapped register and relies on hardware to reset the system.

## Dependencies
Depends on OF matching, platform MMIO mapping, and the sys-off restart framework.

## Integration Points
Selected by `POWER_RESET_BRCMKONA`; it is a board restart provider for Broadcom mobile/Kona platforms.

## Risks
A bad MMIO resource or incompatible register layout prevents reboot. The driver is built-in, so probe ordering and DT correctness are the main runtime concerns.

## Test/Build Signals
Build with `POWER_RESET_BRCMKONA` under ARM or compile-test. Runtime test is a full reboot on supported hardware plus probe failure checks for missing MMIO resources.
