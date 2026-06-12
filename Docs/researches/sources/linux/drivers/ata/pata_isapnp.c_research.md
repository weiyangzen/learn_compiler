# Research: sources/linux/drivers/ata/pata_isapnp.c

## Purpose
- Adds libata support for ISA Plug-and-Play generic IDE controllers.
- Focuses on the lowest-common-denominator case: single-port, PIO0-capable hardware with optional IRQ and optional alternate-status register.

## Important APIs and Data Structures
- Two `ata_port_operations` tables distinguish hardware with an alternate-status/control register from hardware without one; the no-alt variant disables lost-interrupt polling.
- `isapnp_init_one()` is the main probe path and translates PnP resources into a libata host.
- `isapnp_devices[]` matches generic PNP0600 IDE hardware.

## Control Flow
- `module_pnp_driver(isapnp_driver)` registers the PnP driver and sends each matched device to `isapnp_init_one()`.
- Probe validates that at least the primary IO range exists, optionally captures an IRQ, allocates a one-port host, and maps the taskfile IO range.
- If a second PnP port resource exists, probe maps it as `ctl_addr/altstatus_addr` and upgrades the port ops to the normal altstatus-capable variant.
- The host is activated with `ata_sff_interrupt` when an IRQ exists, otherwise with a null handler for polling-style operation.
- Remove simply calls `ata_host_detach()` on the stored host.

## Dependencies
- Depends on ISA PnP core APIs, IO-port mapping helpers, and libata SFF operation.
- Does not depend on PCI or DMA infrastructure.

## Integration Points
- Integrates with libata via `ATA_PIO_SHT(DRV_NAME)`, `ata_host_alloc()`, `ata_sff_std_ports()`, and `ata_host_activate()`.
- Integrates with PnP lifecycle through the `pnp_driver` probe/remove callbacks and `MODULE_DEVICE_TABLE(pnp, ...)`.

## Risks
- The driver hard-limits capability to `ATA_PIO0`, so it intentionally leaves performance on the table for any misreported or more capable hardware.
- Systems without an alternate-status register depend on the `lost_interrupt = ATA_OP_NULL` override to avoid invalid polling behavior.
- ISA-era hardware often has weak firmware descriptions; missing or malformed PnP resources will make probe fail early.

## Test/Build Signals
- Build success is straightforward: the file should compile whenever ISA PnP and libata SFF support are present.
- Runtime signals are successful PnP resource mapping and host activation, with IRQ use only when the PnP description supplies one.
- No selftests exist; validation is limited to successful detection and basic PIO command execution.
