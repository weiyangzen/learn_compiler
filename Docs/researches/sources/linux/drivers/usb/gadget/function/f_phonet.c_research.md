# Research: sources/linux/drivers/usb/gadget/function/f_phonet.c

## Purpose

`f_phonet.c` implements a USB CDC Phonet gadget function. It exposes a Linux Phonet network device over USB using a CDC communication interface and an alternate-setting CDC data interface with bulk endpoints. The driver converts USB bulk traffic into Phonet `sk_buff`s and sends outbound Phonet packets through a single in-flight USB request.

## Important APIs/Data Structures

`struct f_phonet` is the composite-function state: it contains `struct usb_function`, an RX reassembly slot protected by `rx.lock`, the backing `net_device`, IN/OUT endpoints, one transmit request, and a flexible array of OUT requests sized by `phonet_rxq_size`. `struct phonet_port` is the netdev private area and holds a back-pointer to the active USB function plus a lock protecting carrier/link transitions.

The descriptor model uses a CDC communication interface with Phonet-specific subclass and descriptor type, a CDC union descriptor, a no-endpoint data alternate setting 0, and a data alternate setting 1 with bulk OUT/IN endpoints. `pn_netdev_ops` supplies open, close, and transmit hooks. `pn_net_setup()` configures the device as `ARPHRD_PHONET`, point-to-point, no ARP, one-byte address, and Phonet MTU limits.

## Control Flow

`phonet_alloc_inst()` creates the function instance and default Phonet netdev with `gphonet_setup_default()`. `pn_bind()` registers the netdev once per instance if needed, allocates interface IDs, patches the union descriptor, autoconfigures endpoints, assigns descriptors, and allocates the RX request vector plus the single TX request.

When the host selects the data interface altsetting, `pn_set_alt()` disables old endpoints if active, configures and enables endpoints for alt 1, stores `port->usb = fp`, marks carrier on, and queues `phonet_rxq_size` receive requests. Alt 0 leaves the data path inactive. `pn_disconnect()` and `__pn_reset()` turn carrier off, clear `port->usb`, disable endpoints, and drop any partial RX skb.

Transmit starts in `pn_net_xmit()`: it validates `ETH_P_PHONET`, grabs the active function under `port->lock`, fills the single IN request from the skb data, queues it, and stops the netdev queue until `pn_tx_complete()` updates stats, frees the skb, and wakes the queue. Receive allocates a page in `pn_rx_submit()`. `pn_rx_complete()` appends page fragments to a reassembled skb, treats a short USB request as end-of-frame, updates stats, hands the skb to `netif_rx()`, and resubmits the request except on shutdown/reset statuses.

## Dependencies

This file depends on Linux networking, Phonet header operations and MTU constants, USB composite APIs, `u_phonet.h`, and `u_ether.h` helper entry points used for configfs-visible interface names. It also assumes `PAGE_SIZE` is divisible by the 512-byte max packet size and enforces that at compile time.

## Integration Points

The function registers as `phonet` through `DECLARE_USB_FUNCTION_INIT()`. Configfs exposes a read-only `ifname` attribute. The Phonet netdev lifecycle is integrated with gadget binding by `gphonet_set_gadget()`, `gphonet_register_netdev()`, and `gphonet_cleanup()`. The USB data interface is integrated with Linux networking through `net_device_ops`, skb accounting, carrier state, and netdev stats.

## Risks

The transmit path has exactly one IN request and stops the queue, so throughput and latency depend heavily on completion behavior. RX reassembly depends on short packets to delimit frames; malformed or fragmented host traffic can exhaust skb fragments and increments length errors. Static descriptors are patched during bind and require composite descriptor copying to keep multiple bindings safe. Link teardown races are handled with locks, but all paths that touch `port->usb`, endpoint enable state, and `fp->rx.skb` are sensitive to disconnect timing.

## Test/Build Signals

Build signals include successful compilation with Phonet networking and USB gadget composite support. Runtime checks should verify configfs creation, `ifname` output, netdev registration as `upnlink%d`, carrier off before alt 1, carrier on after selecting alt 1, successful Phonet packet TX/RX, correct stats updates, and clean endpoint/request cleanup on disable/unbind. Error-path testing should exercise invalid altsettings, endpoint queue failures, RX overflow, and disconnect while RX fragments are pending.
