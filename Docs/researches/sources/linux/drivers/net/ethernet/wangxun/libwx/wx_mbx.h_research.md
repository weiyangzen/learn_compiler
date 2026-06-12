# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_mbx.h

## Purpose

This header defines the Wangxun PF/VF mailbox register map, status bits, message constants, API-version enum, multicast mode enum, and mailbox helper prototypes. It is the shared contract between PF SR-IOV code, VF code, and the mailbox implementation in `wx_mbx.c`.

## important APIs/data structures

- Register macros define PF and VF mailbox control and memory areas: `WX_PXMAILBOX`, `WX_PXMBMEM`, `WX_VXMAILBOX`, and `WX_VXMBMEM`.
- Status bits define send, acknowledge, ownership, PF status/ACK, and reset indications for mailbox handshakes.
- SR-IOV interrupt/reset macros include `WX_MBVFICR`, request/ack masks, `WX_VFLRE`, and `WX_VFLREC`.
- `enum wx_pfvf_api_rev` describes supported PF/VF mailbox API revisions.
- `WX_VF_*` constants define mailbox commands such as reset, set MAC, set multicast, set VLAN, get queues, get RETA, get RSS key, get link state, and get firmware version.
- `enum wxvf_xcast_modes` defines VF multicast/promiscuous modes.
- Function prototypes expose PF and VF read/write/check operations plus VF mailbox initialization.

## control flow

- This file has no executable control flow. It encodes the register bits and message IDs that `wx_mbx.c` reads and writes.
- PF/VF transaction control flow is built from ownership bits, request/status bits, ACK bits, and optional posted wait helpers declared here.

## Dependencies

- Requires common kernel bitfield macros such as `BIT` and `GENMASK`, provided by the including environment.
- The prototypes depend on `struct wx`; message handlers elsewhere also depend on `struct vf_data_storage` and SR-IOV state from other libwx headers.

## integration points

- `wx_mbx.c` implements all prototypes and uses the register/message macros directly.
- PF SR-IOV code interprets `WX_VF_*` message IDs and fills reply fields such as queue counts and default queue offsets.
- VF drivers use this header to send requests and understand PF control messages such as link status and net-not-running notification.

## Risks

- Register bit definitions are part of a hardware ABI; changing them breaks PF/VF communication.
- Message IDs and API revisions must remain compatible between PF and VF drivers that may be loaded from different kernel builds.
- The mailbox memory size constant limits all message formats; new messages must fit or add a negotiated extension.

## test/build signals

- Build signal: PF and VF mailbox users should compile against the command constants and function prototypes without duplicate definitions.
- Runtime signal: successful VF API negotiation and command/reply exchanges validate the register constants.
- Failure signal: NACKs, unsupported API version handling, or VF timeouts after PF notifications suggest a contract mismatch in this header.
