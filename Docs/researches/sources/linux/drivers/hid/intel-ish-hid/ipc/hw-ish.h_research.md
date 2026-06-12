# Research: sources/linux/drivers/hid/intel-ish-hid/ipc/hw-ish.h

## Purpose
This header defines Intel ISH hardware-layer identifiers and the public IPC hardware operations used by the PCI glue and ISHTP bus layers.

## Important APIs/Data Structures
- PCI device ID macros cover many Intel ISH generations from Cherry Trail through newer LNL/PTL/WCL/NVL IDs.
- Revision ID macros distinguish Cherry Trail stepping-specific register behavior.
- `struct ipc_rst_payload_type` is used for reset management messages.
- `struct ipc_time_update_msg` and `struct time_sync_format` carry host time synchronization data to firmware.
- `struct ish_hw` stores the memory-mapped IPC register base.
- Firmware status enum values name important firmware phases.
- Declarations expose `ish_irq_handler()`, `ish_dev_init()`, `ish_hw_start()`, `ish_device_disable()`, `ish_disable_dma()`, and `ish_set_host_ready()`.

## Control Flow
The header is included by PCI and IPC implementation files. PCI probe uses the device IDs for matching, then calls `ish_dev_init()` and `ish_hw_start()`. IRQ dispatch enters `ish_irq_handler()`. Power/reset paths call DMA disable, host-ready setup, and device disable helpers declared here.

## Dependencies
- Linux PCI and interrupt APIs.
- `hw-ish-regs.h` for register definitions.
- `ishtp-dev.h` for `struct ishtp_device` and hardware ops context.

## Integration Points
- Bridges PCI binding (`pci-ish.c`) with hardware IPC implementation (`ipc.c`).
- Gives ISHTP reset and bus code access to hardware reset through exported wrappers.
- Firmware loader and HID client indirectly depend on these operations through ISHTP client APIs.

## Risks
- PCI ID coverage determines whether the driver binds to a platform; missing IDs prevent hardware support.
- Firmware status names must stay aligned with firmware behavior for diagnostics and reset logic.
- `to_ish_hw()` assumes the hardware-private object is embedded directly after `struct ishtp_device` allocation in `ish_dev_init()`.

## Test/Build Signals
- PCI table construction in `pci-ish.c` validates many ID macros.
- IPC implementation validates function prototypes and time/reset payload structures.
- Runtime build signals include successful probe, interrupt registration, and firmware status sysfs exposure.
