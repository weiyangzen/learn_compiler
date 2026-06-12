# Research: sources/linux/drivers/tty/rpmsg_tty.c

## Purpose
Exposes RPMsg channels named `rpmsg-tty` as raw tty devices (`ttyRPMSG<N>`), allowing userspace to exchange bytes with a remote processor through the tty subsystem.

## Important APIs/Data Structures
`struct rpmsg_tty_port` wraps a `struct tty_port`, an IDR-assigned tty index, and the backing `struct rpmsg_device`. Global state includes `tty_idr`, `idr_lock`, and `rpmsg_tty_driver`. Tty operations are `rpmsg_tty_install()`, `open()`, `close()`, `write()`, `write_room()`, `hangup()`, and `cleanup()`.

## Control Flow
Module init allocates and registers a dynamic raw tty driver, then registers the RPMsg driver. Probe allocates an ID, initializes a tty port, registers the tty device, stores the RPMsg device, and attaches driver data. Inbound RPMsg callbacks copy payloads into the tty flip buffer. Tty writes query endpoint MTU, clamp the write size, and call `rpmsg_trysend()` so userspace is not blocked waiting for an RPMsg buffer.

## Dependencies
Depends on RPMsg core, tty core, tty flip buffers, IDR allocation, and module registration. It does not implement line-level flow control.

## Integration Points
Matches RPMsg service name `rpmsg-tty`, registers `/dev/ttyRPMSG<N>` devices through `tty_port_register_device()`, and uses `rpmsg_get_mtu()`/`rpmsg_trysend()` for transport. Removal hangs up users and unregisters the tty.

## Risks
Write semantics are message-MTU bounded, so larger tty writes complete partially. RX truncation can occur when tty flip buffer space is insufficient. Lifetime depends on IDR removal in the tty port destructor and on remove-time hangup before unregister.

## Test/Build Signals
Build requires RPMsg and tty support. Runtime checks should create an RPMsg `rpmsg-tty` service, verify `ttyRPMSG<N>` appears, exchange data both ways, exercise writes larger than MTU, and remove the remote endpoint while the tty is open.
