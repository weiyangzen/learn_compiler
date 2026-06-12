# Research: sources/linux/drivers/ata/pata_imx.c

## Purpose
- Implements a PIO-only platform libata driver for the Freescale i.MX27 PATA block.
- Programs timing registers directly from the enabled peripheral clock and provides minimal suspend/resume restoration.

## Important APIs and Data Structures
- `struct pata_imx_priv` holds the enabled clock, mapped host-register block, and a saved control register image for resume.
- Timing helpers are `pata_imx_set_timing()` and `pata_imx_set_piomode()`, which derive register values from `ata_timing_compute()` plus static tables `pio_t4`, `pio_t9`, and `pio_tA`.
- `pata_imx_port_ops` inherits from `ata_sff_port_ops` and overrides only 32-bit data transfer, cable detect, and PIO mode programming.

## Control Flow
- `pata_imx_probe()` gets the IRQ, allocates private state, enables the controller clock, allocates a one-port libata host, maps the platform register resource, and wires command/control offsets with `pata_imx_setup_port()`.
- Probe then deasserts hardware reset bits, enables the ATA interrupt source, and calls `ata_host_activate()` with `ata_sff_interrupt`.
- Whenever libata selects a PIO mode, `pata_imx_set_piomode()` recalculates timing bytes and toggles the IORDY bit based on `ata_pio_need_iordy()`.
- Suspend disables interrupts, caches the control register, suspends the libata host, and disables the clock; resume reenables the clock, restores control/interrupt registers, and resumes the host.

## Dependencies
- Depends on platform-device resources, common clock framework APIs, device tree matching, and libata SFF helpers.
- No DMA engine is used; the file header explicitly notes DMA support as future work.

## Integration Points
- Integrates with libata through `ATA_PIO_SHT(DRV_NAME)`, one-port host allocation, and `ata_host_activate()/ata_host_suspend()/ata_host_resume()`.
- Integrates with devicetree via `imx_pata_dt_ids` and standard platform PM hooks through `SIMPLE_DEV_PM_OPS`.

## Risks
- All timing derivation depends on the runtime clock rate; any bad clock parent/rate setup directly distorts programmed PIO timings.
- The driver is PIO-only, so performance and CPU overhead differ substantially from DMA-capable PATA drivers.
- Resume restores only the saved control register and interrupt enable, so any undocumented hardware state not reconstructed by those writes could cause subtle resume-only bugs.

## Test/Build Signals
- Build signals are successful compilation of the platform driver and PM hooks.
- Runtime signals are successful clock enable, mapped resource setup, and stable interrupt-driven PIO transfers after reset deassertion.
- There are no local tests or debugfs hooks; the main validation surface is probe, PIO mode negotiation, suspend, and resume.
