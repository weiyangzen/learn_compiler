# Research: sources/linux/drivers/parport/parport_cs.c

## Purpose

This file is a PCMCIA client driver for PC-style parallel port adapters, originally aimed at Quatech SPP-100 EPP-like cards. It allocates PCMCIA resources, enables the card, and delegates actual port registration to the PC-style parport driver.

## Important APIs/Data Structures

- `parport_info_t` stores the `struct pcmcia_device`, number of registered devices, and registered `struct parport`.
- Module parameter `epp_mode` controls whether the driver forces EPP configuration and reports EPP/tristate modes.
- `parport_ids` matches PCMCIA function ID 3 and selected manufacturer/product IDs.
- `parport_cs_driver` binds probe/remove callbacks to the PCMCIA core.

## Control Flow

- `parport_probe()` allocates `parport_info_t`, stores it in `link->priv`, sets PCMCIA config flags, and calls `parport_config()`.
- `parport_config()` optionally sets `FORCE_EPP_MODE`, loops through configurations with `parport_config_check()`, requires an IRQ, enables the PCMCIA device, and calls `parport_pc_probe_port()` with primary and secondary I/O resources.
- On success, it marks PCSPP and optionally TRISTATE/EPP modes, then records one registered port.
- `parport_cs_release()` unregisters the PC-style parport with `parport_pc_unregister_port()` and disables the PCMCIA device.
- `parport_detach()` releases the card resources and frees `link->priv`.

## Dependencies

- PCMCIA core headers and APIs: resource configuration, CIS IDs, `pcmcia_loop_config()`, `pcmcia_request_io()`, and `pcmcia_enable_device()`.
- PC-style parport support from `<linux/parport_pc.h>`.
- Generic kernel allocation, module, IRQ, and resource APIs.

## Integration Points

- Built when `PARPORT_PC_PCMCIA` is selected, which depends on both PCMCIA and `PARPORT_PC`.
- Delegates low-level register handling entirely to `parport_pc_probe_port()` and `parport_pc_unregister_port()`.
- The card's Linux device object is passed to `parport_pc_probe_port()` for device-model association.

## Risks

- Failure handling in `parport_config()` frees `link->priv`; callers must not reuse it after a failed probe.
- The driver requires an IRQ and fails cards/configurations that expose I/O space without one.
- `epp_mode` is a coarse module-wide switch and may not match every supported PCMCIA adapter.
- The code assumes two I/O resources compatible with PC-style base and high-base register layout.

## Test/Build Signals

- Build signal: requires PCMCIA and `PARPORT_PC` support.
- Probe signal: `parport_pc_probe_port()` should register a port at the PCMCIA resource base with shared IRQ handling.
- Failure signal: notice log from `parport_pc_probe_port()` identifies failed base/IRQ probing.
- Removal signal: card detach should call `parport_pc_unregister_port()` and `pcmcia_disable_device()`.
