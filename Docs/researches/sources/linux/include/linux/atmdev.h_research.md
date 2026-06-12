# Research: sources/linux/include/linux/atmdev.h

## Purpose
This header defines the kernel ATM device-driver API, including VCC state, device state, operation vectors, accounting helpers, registration functions, ioctl extension hooks, and notifier registration.

## Important APIs and Data Structures
Statistics are represented by `struct k_atm_aal_stats` and `struct k_atm_dev_stats`. VCC flags are enumerated as `ATM_VF_*`, with `ATM_VF2VS(flags)` mapping internal flags to visible socket states. `struct atm_vcc` embeds `struct sock` first and stores VPI/VCI, QoS, SAP, device pointer, callbacks, per-device/protocol data, stats, owner, SVC addresses, session pointer, and user backpointer. `struct atm_dev` describes device operations, PHY operations, type, number, private data, addresses, ESI, VPI/VCI range, stats, signal, link rate, refcount, lock, proc entry, class device, and list node. `struct atmdev_ops` and `struct atmphy_ops` define driver callbacks. `struct atm_skb_data` uses skb control buffer space for VCC, options, and accounted truesize. APIs register/lookup/deregister devices, change signal state, insert sockets, release VCCs, charge/allocate skbs, compute PCR goals, asynchronously release VCCs, register/deregister ioctl handlers, and register ATM device notifiers.

## Control Flow
Drivers register `atm_dev` instances with operation vectors, open/close VCCs, send or receive skbs through VCC callbacks, and update signal state through notifiers. Inline accounting helpers charge TX/RX memory to the embedded socket and later return it. `atm_dev_put()` decrements the device refcount and, on final put after removal, calls optional `dev_close()` and releases the class device.

## Dependencies
It includes wait queues, time, socket, bug, skbuff, uio, net sock, atomic, refcount, and `uapi/linux/atmdev.h`; optional dependencies include procfs and compat structures. It uses hlist/rwlock globals for VCC lookup.

## Integration Points
ATM hardware drivers, PHY drivers, ATM sockets, CLIP, br2684-like clients, proc diagnostics, compat ioctl handling, and network-device signal notifiers all integrate through this header.

## Risks
`struct atm_vcc` must keep `struct sock` first for casting. skb control-buffer use through `ATM_SKB()` must not conflict with other users. Memory accounting helpers must be balanced to avoid send/receive buffer leaks or underflows; `atm_return_tx()` warns on impossible refcount transitions. Device refcount release requires `ATM_DF_REMOVED` to be set before final put.

## Test and Build Signals
Build signals include ATM core, drivers, procfs, and compat permutations. Runtime tests should cover device registration/deregistration, VCC open/close/send, memory accounting balance, signal change notifications, ioctl extension registration, and final device release behavior.
