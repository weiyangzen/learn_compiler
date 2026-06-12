# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_irq.c

## Purpose
This file owns IOSM doorbell writes and MSI IRQ registration. It is the boundary between PCIe interrupt resources and IMEM task-queue processing.

## Important APIs/Data Structures
Exports are `ipc_doorbell_fire`, `ipc_acquire_irq`, and `ipc_release_irq`. The internal `ipc_write_dbell_reg` computes a doorbell register address from `ipc_regs`, `doorbell_write`, `doorbell_reg_offset`, and IRQ number. `ipc_msi_interrupt` is the threaded MSI handler.

## Control Flow
Doorbell fire writes data to the selected CP doorbell register. IRQ acquisition allocates exactly `IPC_MSI_VECTORS`, verifies MSI is enabled, and installs `request_threaded_irq` handlers. On interrupt, the handler derives the vector instance from Linux IRQ number, ignores invalid vectors, skips processing while suspended, and defers real work to `ipc_imem_irq_process`.

## Dependencies
It depends on PCIe state from `iosm_ipc_pcie.h` and protocol constants for doorbell semantics. Linux PCI/MSI and IRQ APIs provide resource management.

## Integration Points
MMIO/IMEM boot code uses `ipc_doorbell_fire` for IPC state transitions. PM uses doorbell macros for sleep and HPDA updates. PCIe probe/remove call acquire/release.

## Risks
Wrong vector arithmetic or doorbell offset fields can route events incorrectly. IRQ release decrements `nvec`, so callers must not reuse it after release without reinitialization.

## Test/Build Signals
Signals include successful MSI vector allocation, no `request_threaded_irq` errors, IRQ handler returning `IRQ_HANDLED` for valid vectors, and IMEM receiving deferred IRQ processing.
