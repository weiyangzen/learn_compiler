# Research: sources/linux/drivers/usb/host/ohci-omap.c

## Purpose
`ohci-omap.c` is OMAP1 OHCI platform glue. It manages OMAP clocks, optional GPIO power/overcurrent lines, board-specific root-hub power setup, optional OTG transceiver/HNP support, and PM clock gating around the shared OHCI core.

## Important APIs/data structures
- `struct ohci_omap_priv` stores `usb_host_ck`, `usb_dc_ck`, `power`, and `overcurrent`.
- `omap_ohci_clock_power()` enables/disables the two clocks.
- `ohci_omap_reset()` is the driver override that performs OMAP/board setup before `ohci_setup()`.
- `start_hnp()` integrates OHCI port suspend with OTG HNP state changes.
- Platform data is `struct omap_usb_config`.

## Control flow
Probe validates exactly one MEM and one IRQ resource, creates the HCD with extra private data, obtains GPIOs and clocks, prepares clocks, reserves/maps registers, and calls `usb_add_hcd()`. During reset, the driver configures OTG, enables clocks, invokes platform callbacks such as `ocpi_enable()` and `lb_reset()`, runs `ohci_setup()`, adjusts root-hub power/overcurrent bits for known boards, and turns transceiver or GPIO power on. Remove removes the HCD, disables clocks, detaches the PHY if present, unmaps resources, releases clocks, and drops the HCD. PM suspend/resume calls shared OHCI PM helpers and toggles OMAP clocks.

## Dependencies
Depends on OMAP1 platform data and SoC helper APIs, common clock framework, GPIO descriptors, USB PHY/OTG support, machine detection helpers, resource reservation/ioremap, and shared OHCI functions.

## Integration points
Registers as platform driver `"ohci"` and overrides generic OHCI reset through `ohci_init_driver()`. It publishes `start_hnp` into `struct ohci_hcd` for `ohci_hub_control()` when OTG suspend is requested. Board callbacks in `omap_usb_config` remain important integration hooks.

## Risks
The driver mixes legacy machine-specific setup with generic HCD behavior, so board assumptions can be fragile. Overcurrent GPIO is requested but not actively handled. Error paths after `ohci_setup()` rely on later cleanup to power down resources. OTG setup returns `-EPROBE_DEFER` when the PHY is unavailable and must avoid leaked PHY references on partial failures.

## Test/build signals
Build with OMAP1, platform data headers, GPIO, clock, USB OTG/PHY as applicable. Runtime signals include successful OMAP OSK/Nokia770-specific root-hub setup, OTG HNP transitions, clock gating during suspend/resume, GPIO power behavior, and stable low/full-speed enumeration after resume.
