# Research: sources/linux/drivers/tty/ipwireless/network.c

## Purpose

`network.c` bridges IPWireless hardware channels to Linux PPP and associated tty devices. It registers a `ppp_channel` when the modem tty goes online, pushes outgoing PPP frames to the hardware RAS channel, routes incoming RAS traffic either to PPP or tty consumers, and propagates control-line changes.

## Important APIs/Data Structures

- `struct ipw_network` owns:
  - `hardware`, the lower IPWireless hardware object.
  - `ppp_channel`, the active generic PPP channel when online.
  - `associated_ttys[NO_OF_IPW_CHANNELS][MAX_ASSOCIATED_TTYS]`, per-channel tty sinks.
  - transmit backpressure fields `ppp_blocked` and `outgoing_packets_queued`.
  - `lock` and `close_lock` for IRQ/shutdown/PPP channel coordination.
  - PPP ioctl state: `flags`, `rbits`, async maps, receive ACCM, and MRU.
  - deferred online/offline work items.
- `ipwireless_ppp_channel_ops` supplies `.start_xmit` and `.ioctl` to generic PPP.
- Public functions include packet/control notification, create/free, tty association, PPP open/close, and PPP channel/unit/MRU queries.

## Control Flow

`ipwireless_network_create()` allocates state, initializes locks/work items, records the hardware pointer, and associates the network with the hardware layer. `ipwireless_ppp_open()` schedules `do_go_online()`, which allocates and initializes `struct ppp_channel`, sets default async map and MRU state, registers it with generic PPP, and stores it under the spinlock. `ipwireless_ppp_close()` schedules `do_go_offline()`, which clears and unregisters the PPP channel under `close_lock`.

Outgoing PPP packets enter `ipwireless_ppp_start_xmit()`. The function limits outstanding hardware packets by `ipwireless_out_queue`, prepends the PPP all-stations/UI header, calls `ipwireless_send_packet()` on `IPW_CHANNEL_RAS`, frees the skb on accepted transmit, and sets `ppp_blocked` when the queue is full. Hardware completion calls `notify_packet_sent()`, which decrements the queued count and wakes PPP output if it had been blocked.

Incoming hardware packets enter `ipwireless_network_packet_received()`. For associated tty sinks, RAS-channel packets from a modem tty are sent to `ppp_input()` when DCD is asserted and a PPP channel exists; otherwise data is passed to `ipwireless_tty_received()`. Received PPP frames are normalized by stripping an optional `0xff 0x03` header before creating an skb.

Control-line changes update cached RAS lines and notify associated ttys through `ipwireless_tty_notify_control_line_change()`.

## Dependencies

- Linux generic PPP: `ppp_register_channel()`, `ppp_unregister_channel()`, `ppp_input()`, `ppp_output_wakeup()`, channel index/unit helpers, PPP ioctl constants, and PPP header constants.
- Linux skb and user-copy APIs.
- IPWireless hardware callbacks: `ipwireless_send_packet()`, `ipwireless_associate_network()`, and `ipwireless_stop_interrupts()`.
- IPWireless tty callbacks for data and control-line delivery.

## Integration Points

- Created by `main.c` after hardware initialization and before tty creation.
- TTY objects register themselves by channel through `ipwireless_associate_network_tty()`.
- The hardware layer calls `ipwireless_network_packet_received()` and `ipwireless_network_notify_control_line_change()` when packets or modem-line changes arrive.
- The modem tty uses `ipwireless_ppp_open()`, `ipwireless_ppp_close()`, and PPP query helpers for PPP line discipline ioctls.

## Risks

- The PPP transmit error path increments `outgoing_packets_queued` before sending but does not visibly decrement on immediate `ipwireless_send_packet()` failure, which can cause stale queue pressure unless lower layers still invoke completion.
- The allocation fallback path for skb headroom failure returns `0` without freeing the skb when allocation fails, matching PPP retry semantics but requiring the caller to retain ownership correctly.
- Incoming PPP delivery depends on `ras_control_lines & IPW_CONTROL_LINE_DCD`; incorrect control-line state can route data to tty instead of PPP.
- `associated_ttys` has only two slots per channel and no explicit overflow error report.
- Shutdown depends on `close_lock`, work flushing, and hardware interrupt stop ordering; changing those can reintroduce use-after-free races.

## Test/Build Signals

- Build requires PPP generic interfaces and the IPWireless hardware/tty headers.
- Runtime signals include PPP channel registration when the modem tty opens, `PPPIOCGCHAN`/`PPPIOCGUNIT` returning valid values through the tty ioctl path, and `ppp blocked/unblocked` debug logs under queue pressure.
- Data-path tests should cover skb headroom and non-headroom transmit cases, incoming RAS frames with and without the PPP header, and DCD transitions between tty and PPP routing.
