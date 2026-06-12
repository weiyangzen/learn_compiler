# Research: sources/linux/drivers/usb/musb/musb_host.h

## Purpose
`musb_host.h` defines the host-side MUSB interface and queue-head structure used by the HCD implementation, virtual root hub, and common MUSB core. It also supplies host-only no-op stubs so dual-role/common code can build when host support is disabled.

## Important APIs/data structures
- `struct musb_qh` represents a scheduled host endpoint queue: usbcore endpoint/device, bound hardware endpoint, ring linkage, multiplexing marker, transfer offsets, current segment size, precomputed address/hub/type/interval registers, readiness, endpoint type/number, high-bandwidth multiplier, maxpacket, ISO frame index, and scatterlist iterator state.
- `first_qh()` returns the first queue head on a ring.
- Conditional externs expose host functions: `hcd_to_musb()`, `musb_h_ep0_irq()`, `musb_host_alloc()`, `musb_host_setup()`, `musb_host_cleanup()`, `musb_host_tx()`, `musb_host_rx()`, root disconnect, host free, root hub resume/poke, port suspend/reset, and resume finish work.
- Root hub callbacks `musb_hub_status_data()` and `musb_hub_control()` are always declared for HCD integration.
- `next_urb()` returns the first URB queued on a host endpoint under a QH.

## Control flow
This header does not execute transfer logic itself. It defines the queue topology used by `musb_host.c`: usbcore endpoint URB lists feed `next_urb()`, QHs are placed on control/bulk/periodic rings through `ring`, and hardware endpoints point to active QHs. The conditional stubs short-circuit host calls when host support is not compiled.

## Dependencies
It includes `linux/scatterlist.h` and relies on surrounding MUSB/USB declarations for `struct musb`, `struct musb_hw_ep`, `struct usb_hcd`, `struct urb`, `struct usb_host_endpoint`, and `struct usb_device`.

## Integration points
`musb_host.c` owns most `struct musb_qh` lifecycle and scheduling. `musb_virthub.c` implements the root hub functions declared here. The common interrupt path can call host handlers through this header without being conditionalized at every callsite. Platform glue ultimately triggers the host interrupt paths by installing an ISR into `musb->isr`.

## Risks
- The QH structure stores both usbcore-visible state (`hep->hcpriv`) and hardware binding; stale pointers after giveback or unlink can cause use-after-free if implementation code does not reacquire them.
- `next_urb()` assumes the endpoint URB list is protected by the caller's locking discipline.
- Stubbed functions returning success in non-host builds can mask missing host support unless role checks are correct.

## Test/build signals
Build signals include host-only, gadget-only, and dual-role configurations. Runtime behavior is indirectly validated by HCD URB enqueue/dequeue tests, endpoint disable/unlink tests, root hub requests, and correct maintenance of `hep->hcpriv` and QH rings across URB completion.
