# Research: sources/linux/drivers/usb/gadget/function/f_eem.c

## Purpose
`f_eem.c` implements the USB CDC Ethernet Emulation Model function. It exposes an Ethernet link over a single CDC EEM interface with two bulk endpoints and provides EEM-specific packet wrapping/unwrapping on top of the generic gether network transport.

## Important APIs and Data Structures
- `struct f_eem` embeds `struct gether` and stores the single interface ID.
- `struct in_context` tracks an echo-response skb and endpoint for asynchronous command completion cleanup.
- Descriptor tables define one CDC EEM interface plus full/high/super-speed IN and OUT bulk endpoints with SuperSpeed companion descriptors.
- `eem_set_alt()` configures endpoints and connects gether for altsetting 0.
- `eem_wrap()` adds an EEM header and sentinel Ethernet FCS, plus an optional zero-length EEM packet to avoid USB ZLP ambiguity.
- `eem_unwrap()` parses one or more EEM packets from a USB transfer, handles command packets including echo, validates data packet CRC/sentinel FCS, and queues Ethernet skbs for gether.
- Configfs options use `struct f_eem_opts` and Ethernet configfs macros for `dev_addr`, `host_addr`, `qmult`, and `ifname`.

## Control Flow
- `eem_alloc_inst()` creates options and a default gether netdev; `eem_alloc()` creates a function, increments refcount, attaches gether private data, and assigns wrap/unwrap callbacks plus composite callbacks.
- `eem_bind()` registers or attaches the gether netdev to the gadget, attaches the EEM interface string, allocates one interface ID, autoconfigures IN/OUT endpoints, mirrors endpoint addresses into HS/SS descriptors, assigns descriptors, and increments bind count.
- `eem_setup()` rejects all control requests with `-EOPNOTSUPP`; EEM behavior is carried in bulk packet framing rather than CDC class control requests.
- On activation, `eem_set_alt()` disconnects any old gether state, configures endpoints for current speed, enables ZLP-safe behavior through EEM zero-length packets, resets the CDC filter, and calls `gether_connect()`.
- Transmit path calls `eem_wrap()` to add EEM framing. Receive path calls `eem_unwrap()` to split USB transfers into Ethernet frames or respond to EEM echo commands using freshly allocated USB requests.
- Disable disconnects if active; unbind frees descriptors and detaches the gadget when no bound users remain.

## Dependencies
- Uses USB gadget/composite APIs through `u_ether.h`, Ethernet helpers, CRC32, skb manipulation, and `u_ether_configfs.h`/`u_eem.h`.
- Depends on gether for network-device setup, attach/detach, endpoint I/O, and configfs Ethernet attributes.
- Depends on composite helpers for strings, interface IDs, endpoint autoconfiguration, speed-specific endpoint setup, and descriptor assignment.

## Integration Points
- Available as configfs function name `eem.INSTANCE` and composite function name `"cdc_eem"`.
- Hosts see a CDC EEM communication-class interface with two bulk endpoints rather than ECM's separate control/data interfaces.
- Integrates with the Linux network stack through gether and with configfs through shared Ethernet attributes.
- EEM wrap/unwrap callbacks are the key integration point between USB bulk transfers and Ethernet skbs.

## Risks
- EEM support is less widely deployed than ECM/NCM/RNDIS, so host interoperability may be limited.
- `eem_unwrap()` processes multiple packets per transfer and must carefully maintain skb lengths; malformed headers can produce `-EINVAL` or `-EOVERFLOW`.
- Echo command handling allocates USB requests and buffers in receive context; allocation failures drop responses silently after cleanup.
- The transmit path uses sentinel FCS `0xdeadbeef` by default; interoperability depends on peers accepting the no-CRC option.
- The code sets `is_zlp_ok = 1` because it inserts zero-length EEM packets when needed; regressions here can cause transfer termination ambiguity.

## Test/Build Signals
- Build with `CONFIG_USB_F_EEM` and `CONFIG_USB_U_ETHER`.
- Runtime tests should bind `eem.*`, verify one-interface/two-bulk-endpoint descriptors, bring up host and gadget netdevs, exchange Ethernet/IP traffic, and test transfers with sizes that hit endpoint maxpacket boundaries.
- Protocol tests should include EEM echo commands, malformed short headers, bad CRC/sentinel FCS, multi-frame USB transfers, disable/re-enable, and unbind while traffic is active.
