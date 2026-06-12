# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_mbx.c

## Purpose

This file implements the PF/VF mailbox transport used by Wangxun SR-IOV networking code. It provides PF-side read/write/check helpers for per-VF mailboxes and VF-side posted/unposted read/write helpers for communicating with the PF, including lock acquisition, status-bit polling, acknowledgments, reset detection, and VF mailbox parameter initialization.

## important APIs/data structures

- PF APIs: `wx_write_mbx_pf`, `wx_read_mbx_pf`, `wx_check_for_rst_pf`, `wx_check_for_msg_pf`, and `wx_check_for_ack_pf`.
- VF APIs: `wx_read_posted_mbx`, `wx_write_posted_mbx`, `wx_check_for_rst_vf`, `wx_check_for_msg_vf`, `wx_read_mbx_vf`, `wx_write_mbx_vf`, and `wx_init_mbx_params_vf`.
- Internal lock helpers `wx_obtain_mbx_lock_pf` and `wx_obtain_mbx_lock_vf` acquire ownership bits before touching mailbox memory.
- `struct wx_mbx_info` fields `size`, `mailbox`, `udelay`, and `timeout` define transfer limits and polling behavior.
- Registers and flags are defined by `wx_mbx.h`, including `WX_PXMAILBOX`, `WX_PXMBMEM`, `WX_VXMAILBOX`, `WX_VXMBMEM`, `WX_MBVFICR`, and reset indicators.

## control flow

- PF writes validate message size, acquire the PF mailbox lock for a VF, clear stale request/ack bits, copy dwords into PF-to-VF mailbox memory, mirror status in mailbox memory, and set `WX_PXMAILBOX_STS` to interrupt the VF.
- PF reads clamp size to mailbox capacity, acquire the lock, copy dwords from VF mailbox memory, mirror an ACK, and set `WX_PXMAILBOX_ACK`.
- PF status checks read interrupt-cause or reset registers, test the target VF bit, clear it by writeback, and return `0` or `-EBUSY`.
- VF writes validate size, acquire the VF mailbox lock, clear stale PF status/ack bits, copy dwords into VF mailbox memory, and write `WX_VXMAILBOX_REQ` to notify the PF.
- VF reads acquire the VF lock, copy PF message dwords, and write `WX_VXMAILBOX_ACK`.
- Posted VF operations poll for a PF message or ACK before performing the read or returning completion.

## Dependencies

- Linux PCI delay/polling primitives and internal register access macros from `wx_type.h`.
- Register definitions, message constants, and API enums from `wx_mbx.h`.
- `struct wx`, `struct wx_mbx_info`, and `struct vf_data_storage` are the central state types.

## integration points

- VF driver initialization calls `wx_init_mbx_params_vf` before mailbox transactions.
- PF SR-IOV control paths use the PF read/write/check helpers to service VF requests such as reset, MAC/VLAN updates, queue queries, RSS data, multicast mode, link state, and firmware version messages defined in `wx_mbx.h`.
- VF-side code can use posted helpers when it requires synchronous PF acknowledgment rather than fire-and-forget mailbox writes.

## Risks

- Mailbox size is limited to `WX_VXMAILBOX_SIZE` dwords; oversized PF/VF writes return `-EINVAL`, while reads silently clamp.
- Lock acquisition uses short retry windows; contention or stuck ownership bits return busy/timeouts.
- VF cached mailbox bits are read/clear state in `wx->mbx.mailbox`; mishandling can drop ACK/status/reset notifications.
- PF and VF paths must preserve request/ack ordering or either side can observe stale status and block waiting for an event already consumed.

## test/build signals

- Build signal: symbols and message constants must match `wx_mbx.h` and SR-IOV users.
- Runtime signal: VF probe/API negotiation, PF-serviced VF reset, MAC/VLAN changes, RSS key/RETA requests, and link-state notifications exercise the mailbox.
- Failure signal: repeated `-EBUSY`, invalid message size logs, missing ACKs, or stale reset notifications indicate mailbox ownership or status-bit handling problems.
