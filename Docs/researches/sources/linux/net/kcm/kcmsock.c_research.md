# Research: sources/linux/net/kcm/kcmsock.c

## Purpose
Implements PF_KCM sockets, which multiplex message-oriented application records over attached TCP connections using BPF-based message parsing and the stream parser. It handles socket creation, cloning, attach/unattach ioctls, send/receive, psock reservation, RX/TX scheduling, per-net mux lifecycle, proc integration, and module init/exit.

## Important APIs/Data Structures
- `kcm_proto`, `kcm_dgram_ops`, `kcm_seqpacket_ops`, and `kcm_family_ops` define PF_KCM socket behavior for datagram and seqpacket modes.
- `struct kcm_mux` groups KCM sockets and attached lower sockets (`kcm_psock`) with RX/TX wait lists and stats.
- `struct kcm_sock` represents a user-visible KCM socket with TX work, RX wait/disable state, partial seqpacket send state, and stats.
- `struct kcm_psock` wraps an attached TCP socket, stream parser, BPF parser program, saved callbacks, TX reservation state, RX ready message, and stats.
- `kcm_attach_ioctl()`, `kcm_unattach_ioctl()`, and `kcm_clone()` implement user ioctl operations.
- `kcm_init_net()`/`kcm_exit_net()` manage per-net `struct kcm_net`.

## Control Flow
Module init creates slab caches and a single-thread workqueue, registers the proto, per-net storage, socket family, and proc reporting. Creating a KCM socket allocates a mux, initializes mux lists/locks/hold queue, links the mux into the per-net list, initializes the KCM socket, and places it on the RX waiter list. Cloning allocates a new socket and attaches it to the same mux.

Attach validates the lower socket is established TCP, installs KCM callbacks under the lower socket callback lock, initializes stream parser callbacks, holds the lower socket, links a psock into the mux, and makes it available for TX. RX callbacks feed the stream parser; parsed messages reserve an RX KCM socket or pause the psock with a ready message until a receiver is available. TX send builds skb page-frag chains per logical message; complete messages are queued to the KCM write queue. `kcm_write_msgs()` reserves an available psock, sends skb frags with `sock_sendmsg()`, handles `-EAGAIN` by saving offset, aborts psocks on hard errors, retries from message boundaries, updates stats, and unreserves psocks when done. Release purges pending TX, cancels work, aborts reserved psocks, requeues RX messages, detaches from the mux, and releases the mux when the last KCM socket closes.

## Dependencies
Depends on INET/TCP lower sockets, BPF socket filter programs, stream parser, workqueues, splice/page-frag/skbuff APIs, per-net generic storage, proc helpers from `kcmproc.c`, socket file descriptor helpers, and uapi KCM ioctl structures.

## Integration Points
Registers PF_KCM with the socket layer and exposes `SIOCKCMATTACH`, `SIOCKCMUNATTACH`, and `SIOCKCMCLONE`. Hooks attached TCP sockets by replacing `sk_data_ready`, `sk_write_space`, and `sk_state_change` while saving originals. Calls `kcm_proc_init()`/`kcm_proc_exit()` for procfs visibility. Uses BPF programs to parse record length/boundaries.

## Risks
The core risk is synchronization: mux locks, RX locks, socket locks, callback locks, workqueue execution, and refcounts interact across KCM sockets and lower TCP sockets. A psock can be reserved for TX or RX while being unattached, so deferred cleanup paths must preserve framing and references. Send retry on hard psock failure intentionally restarts whole messages to avoid framing loss. Partial seqpacket messages and zero-frag skb cleanup are edge cases. The local snapshot includes duplicated assignment `txm->frag_offset = 0;`, a minor source-quality risk.

## Test/Build Signals
Build signals are `CONFIG_AF_KCM`, BPF, stream parser, and procfs variants. Runtime signals include PF_KCM socket create/clone/release, attach/unattach TCP sockets with BPF parsers, datagram and seqpacket send/receive, partial sends with `-EAGAIN`, psock abort/retry, receive disable/enable option, splice read/eof, proc stats, per-net namespace teardown, and module unload with no mux/psock leaks.
