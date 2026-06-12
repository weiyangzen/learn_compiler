# Research: sources/linux/drivers/scsi/qlogicfas.c

## Purpose

This file is the ISA-card wrapper for QLogic FAS408 SCSI controllers. It probes user-specified I/O base and IRQ module parameters, allocates a `Scsi_Host`, wires the host template to the shared FAS408 implementation, registers the interrupt handler, adds the host to the SCSI midlayer, and scans attached devices.

## Important APIs/Data Structures

- `__qlogicfas_detect()`: validates module parameters, reserves I/O ports, probes the chip through `qlogicfas408_detect()`, allocates host-private state, registers IRQ, and starts scanning.
- `qlogicfas_detect()`: iterates up to `MAX_QLOGICFAS` configured cards and links private records in the module-global `cards` list.
- `qlogicfas_release()`: removes a host, disables/free IRQ, releases I/O ports, and drops the host reference.
- `qlogicfas_driver_template`: SCSI host template using shared `qlogicfas408_*` callbacks for info, queueing, abort, reset, and BIOS geometry.
- `iobase[]` and `irq[]`: module parameters defining ISA resources. IRQ defaults to `-1`, making explicit configuration required.
- `struct qlogicfas408_priv`: allocated as `Scsi_Host` private data and populated with port, IRQ, initiator ID, host pointer, interrupt type, and info string.

## Control Flow

Module initialization calls `qlogicfas_detect()`. Each configured slot calls `__qlogicfas_detect()`, which rejects missing I/O base or IRQ, reserves the 16-byte region, probes and initializes the chip, allocates a SCSI host, initializes private state, requests the IRQ, registers the host with `scsi_add_host()`, and invokes `scsi_scan_host()`. Failures unwind in reverse order through labels for IRQ, host, and region cleanup.

The queueing and interrupt-time command flow is not implemented here; it is delegated through `qlogicfas_driver_template` to `qlogicfas408.c`. Module exit walks the private `cards` chain and calls `qlogicfas_release()` for each host.

## Dependencies

This file depends on the Linux module, IRQ, I/O port, and SCSI midlayer APIs. Hardware access and controller-specific operations come from `qlogicfas408.h` and its implementation. It uses architecture I/O headers for ISA port access expectations but does not directly perform detailed register programming.

## Integration Points

- SCSI midlayer: `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_remove_host()`, and host-template callbacks.
- IRQ subsystem: `request_irq()` and `free_irq()` bind the shared FAS408 interrupt handler to the host.
- I/O resource management: `request_region()` and `release_region()` protect the controller port range.
- Module parameters expose card resources to boot/module configuration.

## Risks

- Autodetection is intentionally narrow: without valid `iobase=` and `irq=`, no device is registered.
- `qlogicfas_exit()` iterates `cards` while each release may free the host-private allocation containing `next`; this pattern depends on the list memory remaining readable long enough for the loop expression.
- Probe failure paths must preserve strict ordering to avoid leaked I/O regions, IRQs, or host references.
- The driver supports only one queued command (`can_queue = 1`), which is consistent with the shared core but limits concurrency.
- Hardware waits and old ISA/PCMCIA layering assumptions are inherited from the FAS408 core.

## Test/Build Signals

- Build signals: successful compilation with `qlogicfas408` symbols available and module parameter declarations accepted.
- Probe signals: kernel logs should show either no cards found, address busy, probe failure, or successful base/IRQ use followed by SCSI scan.
- Runtime signals: SCSI devices discovered under the registered host and successful completion through the shared FAS408 callbacks.
- Cleanup signals: unloading should remove SCSI hosts and release IRQ/I/O resources without warnings.
