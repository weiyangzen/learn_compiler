# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/ishtp-dev.h

## Purpose
Declares the central ISHTP device model, hardware operation callbacks, device states, shared constants, and exported initialization/start APIs.

## Important APIs/data structures
Defines IPC sizes, FIFO depths, client limits, internal client IDs, `enum ishtp_dev_state`, `struct ishtp_fw_client`, `struct wr_msg_ctl_info`, `struct ishtp_hw_ops`, `struct ishtp_driver_data`, `struct ish_version`, and `struct ishtp_device`. `struct ishtp_device` holds PCI/device pointers, power wait queues, hardware ops, HBM state, client lists, read/write FIFOs, firmware client tables, DMA buffers/maps, loader fields, firmware version info, stats, MTU, and flexible hardware-private storage.

## Control flow
This header does not execute logic, but its fields are the state machine substrate for hardware reset, HBM negotiation, client enumeration, IPC write/read processing, DMA operation, firmware loading, and power transitions.

## Dependencies
Includes Linux spinlocks/types, Intel ISH client interface definitions, `bus.h`, and `hbm.h`. The hardware callbacks must be supplied by the lower ISH transport implementation.

## Integration points
Every ISHTP implementation file uses `struct ishtp_device`. Lower hardware drivers fill `ops`, `pdev`, `devc`, `mtu`, and private `hw[]`; HBM/client/loader code mutate protocol and client state; exported `ishtp_device_init()` and `ishtp_start()` are entry points for provider drivers.

## Risks
Many subsystems share one large mutable structure, increasing risk of lock-ordering and state-transition bugs. `fw_clients_num`, presentation counters, and indices are `uint8_t` despite a 256-client maximum. Flexible `hw[]` requires correct allocation sizing by providers.

## Test/build signals
Build catches cross-file field drift. Runtime validation requires stable initialization, HBM enumeration, DMA negotiation, firmware loader operation, and suspend/resume without stale state across resets.
