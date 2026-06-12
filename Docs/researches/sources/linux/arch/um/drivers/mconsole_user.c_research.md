# Research: sources/linux/arch/um/drivers/mconsole_user.c

## Purpose
Socket-facing user half of the mconsole protocol implementation.

## Important APIs/data structures
Key routines are `mconsole_get_request`, `mconsole_reply_len`, `mconsole_reply`, `mconsole_unlink_socket`, `mconsole_notify`, and the internal `mconsole_parse` command matcher.

## Control flow
Incoming datagrams are received into `struct mc_request`, validated for magic/version/length, then matched to a command descriptor. Reply helpers fragment long replies into protocol-sized packets, and `mconsole_notify` sends structured notifications to an external Unix socket.

## Dependencies
Depends on `mconsole.h`, Unix-domain socket APIs, and lock hooks implemented in `mconsole_kern.c` for notify-socket initialization.

## Integration points
This file is called from `mconsole_kern.c` IRQ and process contexts for all request intake and reply formatting.

## Risks
Protocol validation is minimal but critical. Oversize requests, old version clients, or malformed command names all terminate here, so regressions can brick external management tooling.

## Test/build signals
Signals are successful datagram request handling, multi-packet replies for long outputs, and correctly formed boot or panic notifications.
