# Research: sources/linux/drivers/infiniband/hw/efa/efa_regs_defs.h

## Purpose
This header defines EFA register offsets, reset reason values, and bit masks for register fields used by the low-level communication layer. It documents the register BAR contract for admin queues, AENQ, interrupts, device reset/status, readless MMIO, and event queue doorbells.

## Important APIs/Data Structures
- `enum efa_regs_reset_reason_types` enumerates normal, timeout, init-error, OS/user-triggered, shutdown, and generic reset causes.
- Register offsets include version, capabilities, AQ/ACQ/AENQ base/capability registers, producer/consumer doorbells, interrupt mask, device control/status, MMIO read/response, and EQ doorbell.
- Masks describe version fields, capability fields, queue depths and entry sizes, MSI-X vectors, reset controls, status bits, MMIO read request fields, and EQ doorbell fields.

## Control Flow
There is no executable flow. Low-level EFA communication code reads and writes these offsets while initializing admin queues, polling status, resetting devices, and ringing EQ/admin doorbells.

## Dependencies
- Requires kernel bitmask macros from the broader include context.
- Consumed by EFA communication and PCI initialization code; `efa_main.c` directly names reset reasons during probe, remove, and shutdown.

## Integration Points
- `efa_main.c` calls reset with `EFA_REGS_RESET_NORMAL`, `EFA_REGS_RESET_INIT_ERR`, and `EFA_REGS_RESET_SHUTDOWN`.
- Admin queue setup depends on AQ/ACQ/AENQ base, capability, and doorbell offsets.
- Readless MMIO support depends on `EFA_REGS_MMIO_REG_READ_OFF` and response registers.

## Risks
- Register offset or mask drift can break initialization before higher-level diagnostics are available.
- Reset reason values are part of the device-control ABI; wrong values can obscure cause-of-reset diagnostics.
- Width assumptions are encoded in masks and must match the MMIO access size used by callers.

## Test/Build Signals
- Build catches missing symbol usage but not semantic register mismatches.
- Runtime evidence includes successful device reset, version validation, admin queue initialization, interrupt masking, and EQ doorbell operation.
