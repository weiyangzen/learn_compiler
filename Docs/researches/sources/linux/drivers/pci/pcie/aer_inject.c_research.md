# Research: sources/linux/drivers/pci/pcie/aer_inject.c

## Purpose

`aer_inject.c` implements a software AER error injection misc device. It lets privileged userspace simulate device and Root Port/RCEC AER config-space status, then inject the AER service IRQ so the normal AER interrupt and recovery paths can be exercised without real hardware errors.

## Important APIs/Data Structures

`struct aer_error_inj` is the userspace ABI written to `/dev/aer_inject`; it includes domain, bus, device, function, correctable/uncorrectable status, and header log dwords. `struct aer_error` stores simulated AER config-space fields for one PCI function. `struct pci_bus_ops` records original bus config ops while injection overrides them.

Global lists `einjected` and `pci_bus_ops_list` are protected by `inject_lock`. The module parameter `aer_mask_override` temporarily unmasks selected injected status bits.

## Control Flow

Userspace writes an `aer_error_inj` payload to the misc device. The write path checks `CAP_SYS_ADMIN`, validates size, copies the payload, and calls `aer_inject()`. Injection locates the target device, finds its Root Port or RCEC, checks both have AER capability, reads device masks and uncorrectable severity, allocates or reuses simulated error records, and updates target status/header logs plus root status/source ID fields.

If mask override is disabled, the code rejects fully masked injected errors. It then swaps config ops on the target bus and root bus to `aer_inj_pci_ops`. These ops intercept dword reads/writes of AER status, root status, source ID, and header log fields, emulating write-one-to-clear status semantics. Finally, it finds the AER service device via `pcie_port_find_device()` and calls `irq_inject_interrupt()` on that service IRQ.

Module exit deregisters the misc device, restores original bus ops, and frees simulated errors.

## Dependencies

The injector depends on PCI config-space operations, AER capability offsets cached in `pci_dev`, the port service lookup helper, generic IRQ injection, miscdevice, module infrastructure, and capability checks.

## Integration Points

It integrates with the AER service by faking config-space contents read by `aer.c` and triggering the service interrupt. It uses `PCIE_PORT_SERVICE_AER` from `portdrv.h` and therefore depends on the port service device being present and initialized for the root reporting device.

## Risks

Because it replaces `struct pci_bus` config ops, locking and restoration are critical. Failures after list insertion can leave simulated state until module unload. The write-one-to-clear emulation uses XOR on simulated status fields, so malformed writes could produce behavior that differs from hardware. Injection into devices without initialized AER service data fails, and fully masked errors are rejected unless override is enabled.

## Test/Build Signals

Build signals include `CONFIG_PCIEAER_INJECT` and `GENERIC_IRQ_INJECTION`. Runtime signals include `/dev/aer_inject` registration, successful privileged writes, AER logs showing injected status/header fields, normal recovery behavior, and restoration of original bus ops on module unload. Negative tests should cover missing device, missing Root Port/RCEC, missing AER capability, masked errors, and non-admin writes.
