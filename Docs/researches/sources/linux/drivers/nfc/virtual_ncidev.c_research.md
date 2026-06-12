# Research: sources/linux/drivers/nfc/virtual_ncidev.c

## Purpose
This file implements a misc-device backed virtual NCI controller for NFC simulation/testing. User space opens `/dev/virtual_nci`, exchanges raw NCI frames through read/write, and can query the assigned NFC device index with an ioctl.

## Important APIs/Data Structures
`struct virtual_nci_dev` stores the allocated `struct nci_dev`, a mutex, the pending controller-to-user skb, a wait queue for reads, and a `running` flag. `virtual_nci_ops` provides NCI core callbacks: open, close, and send. The file operations expose `.read`, `.write`, `.open`, `.release`, and `.unlocked_ioctl` through a `miscdevice`.

## Control Flow
Opening the misc device allocates `virtual_nci_dev`, allocates an NCI device with broad protocol masks, initializes synchronization, stores private data, and registers with the NCI core. NCI open/close toggles `running`; close also drops any queued send buffer. When the NCI core sends an skb, `virtual_nci_send()` copies one pending skb, rejects if one is already queued or not running, wakes readers, and consumes the original skb.

User-space reads block until `send_buff` exists, copy up to the requested count, pull consumed bytes from the skb, and free it when drained. User-space writes allocate an skb, copy bytes from user memory, and inject it upward with `nci_recv_frame()`. The ioctl `IOCTL_GET_NCIDEV_IDX` copies `nfc_dev->idx` to user space. Release unregisters and frees the NCI device and private state.

## Dependencies
It depends on the miscdevice framework, mutexes, wait queues, skb allocation, user-copy helpers, and the NCI core API from `<net/nfc/nci_core.h>`.

## Integration Points
The kernel-facing side is the NCI core through `nci_allocate_device()`, `nci_register_device()`, `nci_recv_frame()`, and `nci_ops.send`. The user-facing side is `/dev/virtual_nci` with blocking reads, writes, and ioctl command 0 for NFC index discovery.

## Risks
Only one outbound skb is buffered; concurrent or high-rate NCI sends are rejected with `-1`. `wait_event_interruptible()` returning due to signal maps to `-EFAULT` rather than `-ERESTARTSYS`. The read wait predicate checks `send_buff` without holding the mutex. Writes accept arbitrary byte streams and inject them as NCI frames without protocol validation. The ioctl number is unnamespaced and fixed at 0.

## Test/Build Signals
Build requires NFC NCI support and miscdevice support. Runtime tests should open the misc node, query the NFC index, bring the virtual NCI device up, verify NCI outbound data appears on read, write valid/invalid NCI frames into the core, test partial reads, close while queued data exists, and exercise concurrent readers/writers.
