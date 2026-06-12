# Research: sources/linux/drivers/scsi/pcmcia/aha152x_stub.c

## Purpose
`aha152x_stub.c` is the PCMCIA bus glue for Adaptec AHA152X-compatible SCSI cards such as the APA-1460 and New Media Bus Toaster variants. It allocates PCMCIA resources, translates module parameters into `aha152x_setup`, invokes the core AHA152X probe, and registers a PCMCIA driver ID table.

## Important APIs/Data Structures
- Module parameters `host_id`, `reconnect`, `parity`, `synchronous`, `reset_delay`, and `ext_trans` configure the core driver.
- `scsi_info_t` stores the `pcmcia_device` and resulting `Scsi_Host`.
- `aha152x_config_check()` normalizes I/O windows and requests PCMCIA I/O space.
- `aha152x_config_cs()` builds `struct aha152x_setup` and calls `aha152x_probe_one()`.
- `aha152x_ids` lists supported product-ID tuples.

## Control Flow
`aha152x_probe()` allocates `scsi_info_t`, sets PCMCIA config flags, and immediately calls configuration. `aha152x_config_cs()` loops over CIS configurations, requires an IRQ, enables the card, fills core setup values from the selected resource and module parameters, then calls the core probe. Failure unwinds through `aha152x_release_cs()`. Removal calls release and frees the private object. Resume resets the host through the core helper.

## Dependencies
The stub depends on PCMCIA core APIs, the SCSI mid-layer, and the generic AHA152X header/core compiled through `aha152x_core.c`. It also relies on ioport allocation performed by PCMCIA helpers.

## Integration Points
The `pcmcia_driver` named `aha152x_cs` binds the ID table to probe/remove/resume callbacks. Core integration occurs through `aha152x_probe_one()`, `aha152x_release()`, and `aha152x_host_reset_host()`. Kbuild links this file with `aha152x_core.o`.

## Risks
- `aha152x_release_cs()` calls `aha152x_release(info->host)` without a local null check; partial probe failures rely on the core helper tolerating null or on path discipline.
- I/O resource selection contains Bus Toaster-specific window adjustment that could mis-handle unusual CIS layouts.
- The driver assumes an IRQ is mandatory.

## Test/Build Signals
Build success requires the core AHA152X symbols to link. Runtime signals include PCMCIA ID match, successful I/O/IRQ allocation, `aha152x_probe_one()` returning a host, SCSI scan activity, and successful resume host reset.
