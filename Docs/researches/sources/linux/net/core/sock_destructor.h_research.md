# Research: sources/linux/net/core/sock_destructor.h

## Purpose

`sock_destructor.h` is a small internal helper header for recognizing skb destructors that charge socket write memory. Its only local API, `is_skb_wmem`, lets callers test whether a `struct sk_buff` destructor is one of the write-memory accounting destructors used by generic sockets or TCP.

## Important APIs/Data Structures

The key API is:

```c
static inline bool is_skb_wmem(const struct sk_buff *skb)
```

It checks `skb->destructor` against `sock_wfree`, `__sock_wfree`, and, when `CONFIG_INET` is enabled, `tcp_wfree`. The relevant data structure is `struct sk_buff`, specifically its `destructor` function pointer. The header includes `<net/tcp.h>` to make the TCP destructor visible when configured.

## Control Flow

The function is pure predicate logic. It returns true if the skb destructor is the generic write-buffer destructor, the TCP-specialized write-buffer destructor, or the internal generic variant. Otherwise it returns false. There is no allocation, locking, reference counting, or side effect.

## Dependencies

The helper depends on destructor symbols supplied by the socket and TCP code. `sock_wfree` and `__sock_wfree` are implemented in `sock.c`; `tcp_wfree` is conditionally considered only when INET support is present. Because it is a header-only inline helper, its compilation depends on all included call sites having the correct skb and socket declarations available through the included networking headers.

## Integration Points

This helper is meant for code that needs to distinguish socket write-memory-owned skbs from other skbs without duplicating destructor comparisons. That distinction matters when deciding whether it is valid to apply write-memory release behavior, partial orphaning, or specialized accounting around skbs that still point at a socket.

## Risks

The risk is semantic drift. If new write-memory destructors are added elsewhere and this helper is not updated, callers may fail to recognize valid socket-owned skbs. Conversely, adding a destructor that does not obey the same accounting contract would make callers treat unrelated skb ownership as write-memory ownership. The `CONFIG_INET` guard also means TCP recognition changes with build configuration.

## Test/Build Signals

Build signals are compile-time: this header should compile both with and without `CONFIG_INET`. Functional validation should focus on call sites that branch on `is_skb_wmem`, especially skb orphaning or destructor-sensitive paths. There are no initcalls, exported symbols, or standalone runtime entry points in this file.
