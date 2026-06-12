# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_regs_defs.h

## Purpose
`ena_regs_defs.h` defines ENA MMIO register offsets, reset reason values, and bit masks for core device, admin queue, async event queue, RSS update, MMIO read, and PHC doorbell registers.

## Important APIs/data structures
`enum ena_regs_reset_reason_types` enumerates reset causes used by driver and device interactions, including normal reset, keep-alive/admin timeouts, missed TX completions, invalid request ids, too many RX descriptors, init error, OS-triggered reset, netdev watchdog, shutdown, user trigger, missing interrupt, suspected poll starvation, and malformed RX descriptor.

The remaining definitions are register offsets such as `ENA_REGS_DEV_CTL_OFF`, `ENA_REGS_DEV_STS_OFF`, `ENA_REGS_MMIO_REG_READ_OFF`, and `ENA_REGS_PHC_DB_OFF`, plus masks/shifts for version, capabilities, admin queue sizes, device control/status, MMIO read requests, RSS indirection updates, and PHC request ids.

## Control flow
This header has no executable control flow. It supplies constants to lower ENA communication code and to driver reset paths that record and send reset reasons.

## Dependencies
The file is standalone C preprocessor content. It is coupled to ENA hardware register layout and reset reason ABI.

## Integration points
`ena_netdev.h` and `ena_netdev.c` use reset reason enum values in `ena_reset_device()`, watchdog paths, close/down, PM, shutdown, and restore logic. ENA communication code uses register offsets and masks for admin queue setup, device reset/status polling, MMIO readless mode, RSS table updates, and PHC doorbells.

## Risks
Incorrect offsets or masks can break device initialization, reset, admin queue operation, or feature negotiation. Reset reason enum values are hardware-visible, so reordering or changing numeric values can make diagnostics and device behavior wrong. PHC and RSS register masks must stay aligned with device firmware expectations.

## Test/build signals
Build signal is successful compilation of ENA communication and netdev code. Runtime signals include device reset completing, admin queues initializing, MMIO read mode working, RSS table updates succeeding, PHC timestamp requests working when supported, and reset diagnostics showing expected reason codes.
