# Research: sources/linux/drivers/pmdomain/bcm/bcm2835-power.c

## Purpose
`bcm2835-power.c` provides Broadcom BCM2835-family power domains and reset control using the PM block, ASB bridges, clocks, and reset bits.

## Important APIs/Data Structures
`struct bcm2835_power` owns PM/ASB register bases, onecell data, domain array, and reset controller. `struct bcm2835_power_domain` wraps `generic_pm_domain`, domain ID, provider pointer, and optional clock. Domain names are indexed by `BCM2835_POWER_DOMAIN_*`; reset IDs include V3D, H264, and ISP.

## Control Flow
Probe gets PM block state from the parent MFD, validates ASB bridge IDs, allocates onecell domains, initializes each domain with optional clock and on/off callbacks, adds subdomain dependencies, registers a reset controller, and registers an OF onecell provider. Power-on dispatch handles full PM power islands, ASB bridge subdomains, USB, DSI, CCP2TX, and HDMI-specific LDO/reset sequences. Full power-on ramps inrush current until POWOK, repairs memory, and clears isolation. ASB power-on sequences clocks, reset deassertion, and bridge enablement. Power-off reverses these operations. Reset operations power-cycle the relevant ASB subdomain and report reset-bit status.

## Dependencies
The driver depends on the BCM2835 PM MFD, MMIO, clock APIs, generic PM domains, reset-controller APIs, polling/delay helpers, and BCM2835 dt-binding domain/reset IDs.

## Integration Points
It registers domains on the parent PM node and supplies reset controls for V3D/H264/ISP consumers. Domain dependencies express parent-child relationships such as image to ISP/H264 and image-peri to USB/camera domains.

## Risks
Power sequencing is tightly coupled to hardware. Inrush ramp, memory repair, isolation, ASB stop/ack, and clock/reset order must remain correct. BCM2711/RPiVid paths intentionally bypass some old power-switch code. `of_genpd_add_provider_onecell()` return is not checked, so provider registration failure can be missed. Reset consumers must ensure the power domain is up before requesting reset.

## Test/Build Signals
Build with `CONFIG_BCM2835_POWER`. Runtime validation should cover provider registration, ASB bridge ID checks, each domain's on/off path, timeout handling for POWOK/MRDONE/ASB ACK, subdomain dependencies, reset cycling for V3D/H264/ISP, and coexistence rules with Raspberry Pi firmware-managed domains.
