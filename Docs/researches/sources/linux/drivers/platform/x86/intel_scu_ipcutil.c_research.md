# Research: sources/linux/drivers/platform/x86/intel_scu_ipcutil.c

## Purpose
This module exposes a legacy character-device ioctl interface for userspace SCU IPC register reads, writes, and read-modify-write updates.

## Important APIs/data structures
`struct scu_ipc_data` carries a register count, up to five register addresses, up to five data bytes, and one update mask. Ioctl commands are `INTE_SCU_IPC_REGISTER_READ`, `INTE_SCU_IPC_REGISTER_WRITE`, and `INTE_SCU_IPC_REGISTER_UPDATE`. The module holds one open `struct intel_scu_ipc_dev *scu`.

## Control flow
Module init registers dynamic major `intel_mid_scu`. Open enforces a single opener and obtains the SCU IPC singleton. Ioctl requires `CAP_SYS_RAWIO`, copies the request from userspace, dispatches to the exported SCU IPC register APIs, and copies results back. Release drops the SCU handle. Module exit unregisters the character device.

## Dependencies
The file depends on the SCU IPC exported API, character-device registration, ioctl plumbing, user-copy helpers, capability checks, and mutex serialization.

## Integration points
It consumes `intel_scu_ipc_dev_get()`, `intel_scu_ipc_dev_put()`, `intel_scu_ipc_dev_readv()`, `writev()`, and `update()` from the SCU IPC core. It presents userspace access under the registered char-device name `intel_mid_scu`.

## Risks
The interface exposes raw SCU register access and is gated only by `CAP_SYS_RAWIO`. The count validation rejects zero, three, and values above four even though the structure has five slots, preserving this driver's ABI/firmware expectations. Only one process can open it at a time.

## Test/build signals
Build requires SCU IPC exported symbols. Runtime signals include successful char-device registration, `-ENODEV` if no SCU provider exists at open, `-EBUSY` for concurrent open, and permission failure without `CAP_SYS_RAWIO`.
