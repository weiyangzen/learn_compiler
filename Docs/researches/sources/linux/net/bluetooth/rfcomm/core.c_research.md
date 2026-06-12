# Research: sources/linux/net/bluetooth/rfcomm/core.c

## Purpose
`rfcomm/core.c` implements the RFCOMM protocol engine: L2CAP session management, DLC state machines, frame encoding/decoding, credit/modem control, security confirmation handling, kernel worker scheduling, debugfs reporting, and module lifecycle.

## Important APIs/Data Structures
- Public RFCOMM DLC APIs include `rfcomm_dlc_alloc()`, `rfcomm_dlc_free()`, `rfcomm_dlc_open()`, `rfcomm_dlc_close()`, `rfcomm_dlc_exists()`, `rfcomm_dlc_send()`, `rfcomm_dlc_send_noerror()`, throttle/unthrottle helpers, modem status setters/getters, `rfcomm_dlc_accept()`, `rfcomm_send_rpn()`, and `rfcomm_session_getaddr()`.
- Core state is organized around global `session_list`, `struct rfcomm_session`, and `struct rfcomm_dlc`, protected by `rfcomm_mutex`.
- Frame helpers encode/decode RFCOMM address, control, DLCI, MCC, RPN, length, and FCS fields.
- Module parameters are `disable_cfc`, `channel_mtu`, and `l2cap_ertm`.

## Control Flow
Initialization registers an HCI security callback, starts the `krfcommd` kernel thread, initializes optional TTYs and sockets, and creates debugfs state. The thread opens an L2CAP listener on the RFCOMM PSM, then sleeps on `rfcomm_wq` and processes sessions whenever L2CAP callbacks, timers, or DLC operations schedule work. Outbound open creates or reuses an L2CAP-backed session, links a DLC, negotiates PN, sends SABM, waits for UA, then exchanges MSC before data moves. Inbound SABM/PN calls `rfcomm_connect_ind()` in the socket layer, links an accepted DLC, performs security/deferred setup, and sends UA/MSC. RX parsing validates FCS, dispatches SABM/DISC/UA/DM/UIH, handles MCC commands, and passes data UIH frames to DLC callbacks. TX processing sends pending MSC, grants credits, honors throttling, and drains DLC skb queues.

## Dependencies
The file depends on kernel modules, kthreads, debugfs, wait queues, timers, skb queues, L2CAP kernel sockets, HCI security callbacks, and public RFCOMM definitions from `net/bluetooth/rfcomm.h`. It calls socket-layer `rfcomm_connect_ind()`, TTY/socket init/cleanup functions, L2CAP helpers, and HCI security APIs.

## Integration Points
`sock.c` owns user-facing RFCOMM sockets and supplies incoming connection decisions. `tty.c` can take ownership of a DLC for TTY emulation. L2CAP provides the transport socket. HCI security confirmations drive authentication acceptance/rejection. Debugfs exposes active DLC details under `bt_debugfs`.

## Risks
The protocol has many concurrent actors: timers, the RFCOMM thread, L2CAP callbacks, socket close paths, security callbacks, and TTY takeover. Correct refcounting and lock ordering around `rfcomm_mutex`, DLC locks, socket locks, and timers is critical. Credit-based flow control and non-CFC modem status throttling must remain consistent or data can stall. This snapshot shows duplicated statements such as repeated `rfcomm_session_del()` and repeated timer setting, which are review/build-quality signals even where harmless.

## Test/Build Signals
Build with RFCOMM enabled and with TTY enabled/disabled. Runtime tests should include outbound and inbound RFCOMM socket connections, authentication/deferred setup, disconnect during queued TX, credit exhaustion/replenishment, MSC throttle/unthrottle, malformed FCS rejection, debugfs reads, and module unload cleanup.
