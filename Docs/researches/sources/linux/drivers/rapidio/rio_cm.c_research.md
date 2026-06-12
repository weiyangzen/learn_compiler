# Research: sources/linux/drivers/rapidio/rio_cm.c

## Purpose
`rio_cm.c` implements the RapidIO Channelized Messaging character device. It builds connection-oriented logical channels over RapidIO mailbox data messages, tracks local channels with an IDR, discovers CM-capable peers, exposes an ioctl ABI through `/dev/rio_cm`, and reserves per-mport inbound/outbound mailboxes for CM traffic.

## Important APIs/Data Structures
- Module parameters: `cmbox` selects the RapidIO mailbox and `chstart` selects the dynamic channel range start.
- Packet headers: `struct rio_ch_base_bhdr` and `struct rio_ch_chan_hdr`.
- Core objects: `struct cm_dev`, `struct rio_channel`, `struct chan_rx_ring`, `struct cm_peer`, and `struct conn_req`.
- Channel states: `RIO_CM_IDLE`, `RIO_CM_CONNECT`, `RIO_CM_CONNECTED`, `RIO_CM_DISCONNECT`, `RIO_CM_CHAN_BOUND`, `RIO_CM_LISTEN`, and `RIO_CM_DESTROYING`.
- Character-device operations: `riocm_cdev_open()`, `riocm_cdev_release()`, and `riocm_cdev_ioctl()`.
- Ioctl handlers cover endpoint/mport listing, channel create/close/bind/listen/accept/connect, send, and receive.
- Bus/class interfaces: `riocm_interface` for RapidIO devices and `rio_mport_interface` for local mports.

## Control Flow
- `riocm_init()` registers a class, character device number, mport class interface, RapidIO bus interface, reboot notifier, and `/dev/rio_cm`.
- `riocm_add_mport()` creates a `cm_dev`, reserves outbound and inbound mailboxes, allocates an RX workqueue, posts 128 inbound buffers, initializes TX/RX state, and adds it to `cm_dev_list`.
- Inbound mailbox interrupts call `riocm_inb_msg_event()`, which queues `rio_ibmsg_handler()`. The worker drains inbound messages, refills buffers, validates `RIO_CM_CHAN`, and dispatches control packets to connection handlers or data packets to channel RX rings.
- Outbound completions call `rio_txcq_handler()`, which advances TX accounting and moves queued request packets into free TX slots.
- Active connect uses `riocm_ch_connect()`: transition IDLE to CONNECT, send `CM_CONN_REQ`, wait for `CM_CONN_ACK`, and become CONNECTED.
- Passive accept uses `riocm_req_handler()` to queue a request on a listening channel; `riocm_ch_accept()` creates a new channel, finds the peer, marks it CONNECTED, and sends ACK.
- Close paths remove channels from the IDR, transition to DESTROYING, optionally send `CM_CONN_CLOSE`, release queued RX buffers, and wait for refcount completion.

## Dependencies
- RapidIO core mailbox APIs, device/mport classes, and bus notifications.
- User ABI definitions from `<linux/rio_cm_cdev.h>`.
- IDR, kref, completions, workqueues, cdev, class/device APIs, reboot notifier, user-copy helpers, and networking byte-order helpers.
- Remote devices must advertise RapidIO data messaging through source and destination operation bits.

## Integration Points
- Registers as a RapidIO bus `subsys_interface` so newly added endpoint devices become CM peers.
- Registers as a RapidIO mport `class_interface` so mports become CM service providers.
- Uses `/dev/rio_cm` ioctls as the user-space control and data plane.
- Uses RapidIO mailbox callbacks for packet transport.
- On reboot, sends close notifications for connected channels.

## Risks
- The implementation assumes `rio_add_outb_message()` copies transmit buffers into hardware-owned storage; direct-buffer mport drivers would break lifetime assumptions.
- Channel lifetime is subtle: IDR removal, kref completion, file release, peer removal, and close packets all interact.
- RX buffers handed to user space are tracked separately; missing `riocm_ch_free_rxbuf()` would leak until channel teardown.
- `cm_ep_get_list()` allocates based on requested entries but copies `info[0] + 2` words back, which depends on caller sizing matching the request.
- Peer and mport removal can asynchronously reset or close channels used by blocked ioctl callers.

## Test/Build Signals
- Built as a late-init RapidIO CM module with character-device registration.
- Runtime signals include `/dev/rio_cm`, class registration logs under debug, mport mailbox reservation failures, and ioctl return codes.
- Useful tests include two CM-capable RapidIO endpoints, active/passive channel setup, blocking and nonblocking accept/receive, TX queue saturation, peer removal, mport removal, and reboot notifier close handling.
