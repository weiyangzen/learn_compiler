# Research: sources/linux/include/linux/mailbox/riscv-rpmi-message.h

## Purpose
Provides the Linux mailbox message contract for RISC-V RPMI services. It defines wire-level message headers, service group identifiers, mailbox attribute/message types, helper initializers, and RPMI-to-Linux error mapping.

## Important APIs/Data Structures
- `struct rpmi_message_header`, `struct rpmi_message`, and `struct rpmi_notification_event` describe little-endian RPMI wire payloads.
- `enum rpmi_error_codes` and `rpmi_to_linux_error()` normalize firmware/RPMI failures to Linux errno values.
- `enum rpmi_clock_service_id` and `enum rpmi_sysmsi_service_id` name supported clock and system MSI service operations.
- `struct rpmi_mbox_message` is the Linux-side mailbox object, using a union for attribute, request/response, and notification payloads.
- `rpmi_mbox_init_*()` helpers initialize messages for attribute access and send-with/without-response transactions.
- `rpmi_mbox_send_message()` wraps `mbox_send_message()` and then explicitly reports completion through `mbox_client_txdone()`.

## Control Flow
A client initializes `struct rpmi_mbox_message` for the desired type, submits it on a mailbox channel, waits according to mailbox client policy, then checks `msg->error` and optional response fields. Notifications arrive as `RPMI_MBOX_MSG_TYPE_NOTIFICATION_EVENT` instances populated by the transport.

## Dependencies
Includes `linux/errno.h`, `linux/mailbox_client.h`, `linux/types.h`, and `linux/wordpart.h`. It depends on generic mailbox channels and Linux endian integer types for the RPMI wire format.

## Integration Points
Bridges RISC-V platform management service drivers, RPMI mailbox transport code, and generic mailbox client completion semantics. Clock and MSI service drivers can share this common envelope instead of open-coding mailbox payload setup.

## Risks
`servicegroup_id`, lengths, and tokens are little-endian wire fields and must not be treated as native-endian in transport code. `rpmi_mbox_send_message()` always calls `mbox_client_txdone()`, so clients/controllers must be configured consistently with software-ack TX completion. Unknown or vendor RPMI errors collapse to `-EOPNOTSUPP`, which can hide detail unless callers log the raw RPMI code.

## Test/Build Signals
Build signals are RISC-V RPMI mailbox, clock, and MSI users compiling against the helper initializers. Runtime validation should cover attribute reads, request/response length reporting, notification delivery, timeout mapping, and software TX-done completion.
