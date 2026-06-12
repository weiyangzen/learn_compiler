# Research: sources/linux/include/linux/hisi_acc_qm.h

## Purpose
This header defines the shared HiSilicon accelerator Queue Manager interface used by crypto/compression accelerator drivers, SR-IOV support, debugfs, error handling, UACCE, and live migration support.

## Important APIs/Data Structures
It defines QM register offsets/masks, mailbox and doorbell commands, hardware version/function enums, queue and device states, debug/error/capability structures, `struct hisi_qm`, `struct hisi_qp`, list helpers, module parameter validators, and APIs for init/start/stop, QP allocation/send/free, SR-IOV, mailbox, debugfs, PM, error recovery, SGL pools, and algorithm registration.

## Control Flow
Drivers initialize `hisi_qm`, discover capabilities, allocate DMA queues, start the QM, allocate/send QPs, process completions/errors, and stop/reset during shutdown, PM, or PCI error recovery. Mailbox and doorbell paths coordinate hardware state.

## Dependencies
It includes bitfield, debugfs, iopoll, module, and PCI headers, and references DMA, scatterlist, UACCE, workqueue, IDR, and PCI error recovery types.

## Integration Points
HiSilicon SEC/HPRE/ZIP drivers share this layer for hardware queue management, crypto registration, user acceleration, SR-IOV VFs, debug diagnostics, and VFIO migration driver lookup.

## Risks
Register masks are hardware ABI. Queue lifetime, reset races, DMA ownership, mailbox locking, SR-IOV state, and error isolation thresholds are high-risk. Parameter validation protects VF and UACCE mode bounds.

## Test/Build Signals
Build HiSilicon accelerator drivers with PCI, debugfs, SR-IOV, PM, and UACCE options. Runtime validation should cover queue allocation, send/completion, reset recovery, debugfs dumps, VF enable/disable, and PCI error callbacks.
