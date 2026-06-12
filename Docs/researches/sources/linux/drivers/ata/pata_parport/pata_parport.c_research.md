# Research: sources/linux/drivers/ata/pata_parport/pata_parport.c
## Purpose
This file is the core of the parallel-port ATA subsystem. It bridges parport devices and protocol backends into a libata host, manages protocol registration, probes ports and units, and exposes sysfs controls for manual device creation and deletion.

## Important APIs/Data Structures
The main moving parts are `struct pi_adapter`, the exported `pata_parport_register_driver()` and `pata_parport_unregister_driver()` APIs, the custom libata `pata_parport_port_ops`, and the attach/remove helpers such as `pi_init_one()`, `pi_release()`, `pata_parport_attach()`, `pata_parport_detach()`, `new_device_store()`, and `delete_device_store()`. Global `idr` and `ida` allocators track registered parports, protocols, and per-device IDs.

## Control Flow
Module init registers a private bus type, a root device, two sysfs bus attributes, and a parport driver. Protocol modules call `pata_parport_register_driver()`, which adds them to the protocol registry and optionally probes all known parports; successful matches go through `pi_init_one()`, which allocates a `pi_adapter`, claims a parport device, asks the protocol to probe units and modes, allocates a libata host, permanently claims the parport, and activates libata in PIO polling mode.

## Dependencies
The file depends on libata SFF helpers, the parport subsystem, generic driver/bus/device infrastructure, `idr`/`ida` allocators, and the protocol contract from `pata_parport.h`. Because libata cannot sleep in its hot path, the code also depends on parport claiming semantics that let it hold the port across the life of the host.

## Integration Points
All protocol backends in `drivers/ata/pata_parport/` integrate through the exported registration API and the `struct pi_protocol` callback table. Userspace integrates through the `new_device` and `delete_device` sysfs bus attributes, and the module also registers the `paride` alias so older userspace expectations can still find it.

## Risks
The biggest architectural tradeoff is explicit in the comments: once a libata host is activated, the driver keeps the parport claimed and the protocol connected, which blocks chained devices and printers from sharing that port. The code also mixes bus management, probing, sysfs control, and ATA taskfile emulation in one file, so lifecycle bugs can affect both discovery and I/O behavior.

## Test/Build Signals
The `probe` module parameter controls whether automatic probing runs on driver or port registration, which is a useful runtime signal during testing. Successful operation is also visible through protocol registration log lines, adapter attach messages, and the ability to add or remove instances through the two sysfs bus attributes.
