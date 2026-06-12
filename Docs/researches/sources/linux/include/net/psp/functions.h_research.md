# Research: sources/linux/include/net/psp/functions.h

## Purpose
Declares PSP core helper functions and inline socket/SKB association helpers used for encrypted transport encapsulation/decapsulation.

## Important APIs/Data Structures
`psp_dev_register`, `psp_dev_unregister`, `psp_dev_encapsulate`, `psp_dev_rcv`, assoc put/free helpers, timewait copying, reply-decrypted marking, association lookup helpers, validation helpers, and overhead calculation.

Source inventory: 5 structs, 0 enums, 0 callback typedefs, 0 macros, and 19 function declarations or inline helpers. Representative structs: `inet_timewait_sock`, `psp_dev`, `psp_dev_caps`, `psp_assoc`, `psp_skb_ext`. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `psp_dev_create`, `psp_dev_unregister`, `psp_dev_encapsulate`, `psp_dev_rcv`, `psp_assoc_put`, `psp_assoc_drv_data`, `psp_sk_assoc_free`, `psp_twsk_init`, `psp_twsk_assoc_free`, `psp_reply_set_decrypted`, plus 9 more.

## Control Flow
With PSP enabled, sockets carry an RCU-protected association, transmit paths encapsulate with SPI/device generation data, receive paths validate SKB extensions and decapsulation status, and timewait sockets inherit association state. Disabled configs return no-op or drop-reason stubs.

## Dependencies
The header includes `<linux/skbuff.h>`, `<linux/rcupdate.h>`, `<linux/udp.h>`, `<net/sock.h>`, `<net/tcp.h>`, `<net/psp/types.h>`. Its include guard is `__NET_PSP_HELPERS_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#if `.

## Integration Points
Connects PSP device state, socket extensions, SKB extensions, inet timewait sockets, UDP encapsulation overhead, and drop-reason reporting.

## Risks
RCU association lookup, generation validation, disabled-config stubs, and SKB extension flags are security-sensitive; false positives could treat unauthenticated packets as decrypted.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/psp/functions.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
