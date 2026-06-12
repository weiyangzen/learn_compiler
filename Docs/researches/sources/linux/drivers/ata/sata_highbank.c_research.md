# Research: sources/linux/drivers/ata/sata_highbank.c

## Purpose
This file is a Calxeda Highbank AHCI platform driver with substantial PHY and enclosure-management customization. It layers on top of generic AHCI support to tune combo PHY lanes, implement SGPIO LED messaging, and replace hardreset behavior for unreliable Gen3 link bring-up.

## Important APIs/data structures
- `struct phy_lane_info`: per-SATA-port mapping to combo-PHY base, lane number, PHY device selector, and TX attenuation.
- `struct ecx_plat_data`: SGPIO/LED wiring description, clock counts, and port-to-SGPIO mapping.
- SGPIO helpers: `ecx_parse_sgpio()`, `ecx_led_cycle_clock()`, and `ecx_transmit_led_message()`.
- PHY register helpers: `__combo_phy_reg_read()`, `__combo_phy_reg_write()`, `combo_phy_wait_for_ready()`, `combo_phy_read()`, and `combo_phy_write()`.
- PHY override helpers: `highbank_cphy_disable_overrides()`, `cphy_override_tx_attenuation()`, `cphy_override_rx_mode()`, `highbank_cphy_override_lane()`, and `highbank_initialize_phys()`.
- `ahci_highbank_hardreset()`: retries hardreset with PHY override sequencing to work around unreliable Gen3 link training.
- `highbank_set_em_messages()`: wires SGPIO GPIOs and enables AHCI enclosure-management message support.
- `ahci_highbank_probe()`: allocates AHCI private state, initializes PHY mappings and LED support, sets capability flags, and activates the generic AHCI host.

## Control flow
Probe maps the AHCI MMIO region, initializes combo-PHY metadata from DT with `highbank_initialize_phys()`, saves AHCI initial config, derives capabilities such as NCQ/PMP/64-bit DMA, builds LED/SGPIO support through `highbank_set_em_messages()`, allocates the ATA host, resets and initializes the AHCI controller, then activates it via `ahci_host_activate()`. Runtime LED updates come through `ecx_transmit_led_message()`, which bit-bangs SGPIO patterns under a spinlock. Hardreset stops the AHCI engine, clears D2H FIS space, repeatedly disables overrides, performs `sata_link_hardreset()`, reapplies lane overrides, and retries if the device is present but the link did not come online, then restarts the engine and classifies the device if successful. Suspend and resume wrap the standard AHCI controller reinitialization flow.

## Dependencies
- Generic AHCI infrastructure from `ahci.h`.
- Device-tree, GPIO descriptor, and platform-device APIs.
- libata host/port abstractions.
- Spinlocks protecting shared PHY and SGPIO access.

## Integration points
- Registered as platform driver `highbank-ahci` with OF match `calxeda,hb-ahci`.
- Inherits most behavior from generic `ahci_ops` and only overrides hardreset and LED message transmission.
- Uses enclosure-management flags `ATA_FLAG_EM | ATA_FLAG_SW_ACTIVITY`.
- Suspend/resume integrates with generic AHCI reset/reinit sequence.

## Risks
- PHY handling is highly platform-specific and relies on out-of-band register pokes guarded by global spinlocks.
- The hardreset workaround retries up to 100 times, which improves robustness but also signals underlying PHY instability.
- LED support depends on DT GPIO wiring and SGPIO ordering properties; misconfiguration affects enclosure signaling.
- `highbank_initialize_phys()` returns `0` on some mapping failures after partially consuming resources, which may obscure setup issues.

## Test/build signals
- Platform AHCI module with OF matching and PM support.
- Capability flags are derived from controller CAP and port map at probe time.
- Presence of enclosure-management integration and custom hardreset path are strong indicators of hardware-specific bring-up complexity.
