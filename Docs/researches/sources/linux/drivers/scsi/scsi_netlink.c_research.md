# Research: sources/linux/drivers/scsi/scsi_netlink.c

## Purpose

`scsi_netlink.c` implements the SCSI transport netlink endpoint. It creates and destroys the kernel netlink socket used for SCSI transport messages and validates incoming messages before dispatching them to transport-specific handlers.

## Important APIs/data structures

- `struct sock *scsi_nl_sock`: global SCSI transport netlink socket, exported GPL-only.
- `scsi_netlink_init()`: registers the `NETLINK_SCSITRANSPORT` kernel socket with an input callback and group count.
- `scsi_netlink_exit()`: releases the socket if it was created.
- `scsi_nl_rcv_msg(struct sk_buff *skb)`: private receive loop for netlink messages.
- Message structures and constants from `<scsi/scsi_netlink.h>`: `struct scsi_nl_hdr`, `SCSI_TRANSPORT_MSG`, `SCSI_NL_VERSION`, `SCSI_NL_MAGIC`, `SCSI_NL_TRANSPORT`, `SCSI_NL_SHOST_VENDOR`.

## Control flow

The receive handler walks each aligned netlink message in the skb. It rejects partial headers, wrong netlink message types, mismatched SCSI netlink version or magic, callers without `CAP_SYS_ADMIN`, and messages whose advertised payload length exceeds the netlink length. For `SCSI_NL_TRANSPORT`, only the vendor host message case is recognized, but it currently returns `-ESRCH`; unknown message types return `-EBADR`. Errors or messages requesting acknowledgement are completed with `netlink_ack()`, then the skb is advanced with `skb_pull()`.

## Dependencies

This file depends on the kernel netlink APIs, security capability checks, skb helpers, and SCSI netlink UAPI definitions. It includes `scsi_priv.h` for SCSI-private declarations and exports `scsi_nl_sock` for transport users.

## Integration points

`scsi_priv.h` declares `scsi_netlink_init()`, `scsi_netlink_exit()`, and `scsi_nl_sock` under `CONFIG_SCSI_NETLINK`. SCSI subsystem init/exit code can call these wrappers without depending directly on this source file. Transport classes can use the exported socket to publish or receive transport events.

## Risks

The receive path is a privileged interface, so length validation and capability checks are critical. The dispatch implementation is mostly a stub for `SCSI_NL_SHOST_VENDOR`, so callers may receive acknowledgements but no useful operation. `scsi_netlink_exit()` releases the socket but does not set `scsi_nl_sock` back to `NULL`, so callers must honor subsystem teardown ordering.

## Test/build signals

Build coverage requires `CONFIG_SCSI_NETLINK`. Runtime signals include successful creation of the netlink socket, warning logs for malformed messages, and `netlink_ack()` error returns for invalid type, version, privilege, or unsupported transport/message combinations.
