# Research: sources/linux/net/bluetooth/sco.c

## Purpose
`sco.c` implements Bluetooth SCO/eSCO sockets for synchronous audio transport over PF_BLUETOOTH/BTPROTO_SCO.

## Important APIs/Data Structures
- `struct sco_conn` binds an HCI SCO/eSCO connection to at most one socket, with spinlock, delayed timeout work, MTU, and kref lifetime management.
- `struct sco_pinfo` extends Bluetooth socket state with source/destination addresses, flags, voice setting, codec selection, and the active `sco_conn`.
- `sco_sock_ops` implements the SCO socket API: release, bind, connect, listen, accept, getname, sendmsg, recvmsg, shutdown, sockopts, poll, ioctl, and timestamps.
- HCI integration functions include `sco_connect_ind()`, `sco_recv_scodata()`, and HCI callback handlers for connect/disconnect confirmations.
- Module parameter `disable_esco` forces classic SCO connection creation instead of eSCO where possible.

## Control Flow
Socket create allocates a Bluetooth socket with default CVSD voice/codec settings. Outbound connect resolves an HCI route, selects SCO or eSCO, validates transparent-airmode capability, calls `hci_connect_sco()`, creates or reuses a `sco_conn`, attaches the socket, and waits for `BT_CONNECTED`. Inbound connection indication scans listening sockets and can request deferred setup. HCI connect confirmation creates a connection object and either completes an outbound socket or creates/queues an accepted child socket. Sendmsg builds one SCO skb and sends it through `hci_send_sco()` when connected. Receive data looks up the HCI connection by handle, holds the `sco_conn`, and queues the skb to the socket. Close/shutdown tears down the channel, clears timers, and zaps orphaned sockets.

## Dependencies
The file depends on Bluetooth socket helpers, HCI connection management, codec/offload APIs, debugfs/procfs, delayed work, krefs, and user copy helpers for socket options. It includes `net/bluetooth/sco.h` for public SCO socket structures and constants.

## Integration Points
Registered through `sco_init()` as BTPROTO_SCO and with HCI callbacks for SCO/eSCO connect/disconnect. HCI data receive paths call `sco_recv_scodata()`. Userspace controls voice, packet-status, PHY, MTU, deferred setup, and codec options through Bluetooth/SCO socket options.

## Risks
The main risks are lifetime races between HCI disconnect, delayed timeout work, socket close, and receive delivery. The code uses krefs, socket holds, and `hdev->lock` assumptions to mitigate this. Codec option handling copies variable-sized capability structures to/from userspace and needs strict bounds. This snapshot contains duplicated statements in `sco_connect()` and `sco_sock_getname()`, which may indicate compile or merge errors.

## Test/Build Signals
Build the SCO layer with Bluetooth core enabled and verify proto registration. Runtime tests should cover bind/listen/accept, outbound SCO and eSCO connect, deferred setup accept, transparent airmode rejection on unsupported hardware, send MTU enforcement, receive path for empty/nonempty SCO packets, disconnect cleanup, codec getsockopt/setsockopt, and debugfs/procfs reads.
