# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/commonring.c

## Purpose
Implements a generic circular descriptor ring used by message-buffer style bus/protocol code. It abstracts read/write pointer management, reservation, completion, cancellation, and host/device pointer synchronization callbacks.

## Important APIs/data structures
Operates on `struct brcmf_commonring`. Public routines register callbacks, configure depth/item size/buffer, lock/unlock with IRQ-save spinlocks, check write availability, reserve one or many items, complete or cancel writes, get read pointers, and complete reads.

## Control flow
Configuration initializes the ring and writes host-side r/w pointers through callbacks. Writers reserve entries by advancing `w_ptr` while keeping one slot empty, then call `write_complete` to publish `w_ptr` and ring the device doorbell. Readers update device write pointer, return contiguous readable items from `r_ptr`, then advance and publish `r_ptr` on completion. Low-space paths refresh remote pointers once before declaring full and set `was_full` hysteresis until enough space returns.

## Dependencies
Uses Linux spinlocks, netdevice types, `brcmu_utils.h`, `brcmu_wifi.h`, `core.h`, and `commonring.h`.

## Integration points
PCIe/msgbuf code supplies callback implementations that write/read hardware or shared-memory ring pointers and ring device interrupts. The generic logic is transport-independent.

## Risks
Pointer arithmetic assumes `buf_addr` supports byte-wise addition; kernel C usually needs `void *` arithmetic only as a GNU extension. Incorrect callback ordering can drop descriptors or ring the device before data is visible. `write_cancel` does not handle arbitrary wrap cases beyond expected recent reservations.

## Test/build signals
Build coverage comes from msgbuf users. Runtime signals are flow stalls, ring-full behavior, and successful descriptor exchange under high TX/RX load.
