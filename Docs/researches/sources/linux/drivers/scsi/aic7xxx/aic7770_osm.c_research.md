# Research: sources/linux/drivers/scsi/aic7xxx/aic7770_osm.c

## Purpose
`aic7770_osm.c` is the Linux operating-system module glue for AIC7770-based EISA controllers in the AIC7xxx driver. It maps I/O resources, maps IRQs to the shared AIC7xxx ISR, registers an EISA driver, allocates/configures `ahc_softc` instances, and tears them down on device removal.

## Important APIs/Data Structures
- `aic7770_map_registers()` reserves the EISA I/O region and records PIO bus-space information in `ahc`.
- `aic7770_map_int()` requests the Linux IRQ using `ahc_linux_isr`, choosing shared interrupts unless the hardware flag indicates edge-triggered operation.
- `aic7770_probe()` is the EISA device probe callback that allocates an AIC7xxx softc and calls `aic7770_config()`.
- `aic7770_remove()` disables interrupts, removes the SCSI host if registered, and frees the AIC7xxx softc.
- `aic7770_ids[]` maps Linux EISA IDs to indices in `aic7770_ident_table`.

## Control Flow
The AIC7xxx Linux EISA entry point `ahc_linux_eisa_init()` registers `aic7770_driver`. During probe, the code computes the EISA I/O base from the slot base plus `AHC_EISA_SLOT_OFFSET`, creates a name like `ahc_eisa:<slot>`, allocates an `ahc_softc`, assigns the Linux device pointer, and calls `aic7770_config()` with the identity selected by `edev->id.driver_data`.

If configuration succeeds, the probe stores `ahc` as driver data and calls `ahc_linux_register_host()` to expose the controller to the SCSI mid-layer. Removal reverses that by removing the host, disabling interrupts under the AIC7xxx lock, and calling `ahc_free()`.

## Dependencies
- Linux device and EISA bus APIs.
- AIC7xxx OSM/core APIs from `aic7xxx_osm.h`, including `ahc_alloc()`, `ahc_free()`, `ahc_linux_isr`, `ahc_linux_register_host()`, locking helpers, and `aic7xxx_driver_template`.
- Product configuration from `aic7770.c` through `aic7770_config()` and `aic7770_ident_table`.

## Integration Points
- Included in the `aic7xxx` aggregate object when `CONFIG_EISA` is enabled.
- Registers with the Linux EISA core through `eisa_driver_register()` and unregisters through `eisa_driver_unregister()`.
- Bridges Linux resources to the bus-neutral AIC7xxx core by filling `ahc->tag`, `ahc->bsh.ioport`, `ahc->platform_data->irq`, and `ahc->dev`.

## Risks
- If `ahc_alloc()` fails after `kstrdup()` succeeds, the allocated name is not explicitly freed in this file; ownership expectations depend on `ahc_alloc()` failure behavior and surrounding core conventions.
- Probe error handling sets `ahc->bsh.ioport = 0` before `ahc_free()` after configuration failure, so resource cleanup depends on how far configuration progressed.
- IRQ sharing selection must match edge/level hardware configuration to avoid lost or spurious interrupts.
- Removal assumes `ahc->platform_data` is valid enough to test for a registered host.

## Test/Build Signals
- Builds with `CONFIG_EISA` as part of `aic7xxx-y`.
- EISA match table should bind IDs `ADP7771`, `ADP7756`, `ADP7757`, `ADP7782`, `ADP7783`, and `ADP7770`.
- Probe success is indicated by successful `aic7770_config()` and `ahc_linux_register_host()`.
- Remove testing should confirm `scsi_remove_host()`, interrupt disable, IRQ/resource release via `ahc_free()`, and EISA unregister all complete cleanly.
