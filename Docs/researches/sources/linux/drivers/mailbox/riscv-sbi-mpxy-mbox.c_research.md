# Research: sources/linux/drivers/mailbox/riscv-sbi-mpxy-mbox.c

## Purpose
`riscv-sbi-mpxy-mbox.c` implements the RISC-V SBI Message Proxy (MPXY) mailbox controller. It discovers SBI MPXY channels, exposes supported message protocols as mailbox channels, and currently translates RPMI mailbox messages to SBI MPXY calls with optional notification delivery through polling or MSI.

## Important APIs/data structures
Per-CPU shared memory state is `struct mpxy_local`, with virtual/physical address and active flag. `struct mpxy_mbox` is the controller state, including channel count, channel array, MSI mapping, and embedded mailbox controller. `struct mpxy_mbox_channel` stores channel ID, standard attributes, RPMI attributes, notification buffer, transfer size, MSI index/IRQ, and started state. SBI attribute layouts include `sbi_mpxy_channel_attrs`, `sbi_mpxy_rpmi_channel_attrs`, and notification/channel ID shared-memory structures.

## Control flow
Probe ensures the SBI MPXY extension is available, gets shared-memory size, installs CPU-hotplug setup to allocate and register per-CPU shared memory, marks singleton initialization, allocates controller state, discovers channel count and IDs via SBI calls, reads standard and RPMI attributes, allocates notification buffers, assigns MSI indices where supported, initializes mailbox channels, optionally configures platform MSIs, and registers the controller. Firmware xlate matches two cells: channel ID and protocol ID. `send_data()` supports RPMI messages by servicing local attribute requests or issuing SBI send-with-response/send-without-response calls. `peek_data()` drains notification events with `GET_NOTIFICATION_EVENTS` and converts RPMI notification events to mailbox RX callbacks. Startup enables per-channel MSI and event state when supported; shutdown disables them.

## Dependencies
The driver depends on SBI v1.0 MPXY extension calls, RISC-V IMSIC/MSI infrastructure, per-CPU memory, CPU hotplug state, OF or ACPI platform matching, RPMI mailbox message definitions, and the mailbox controller framework.

## Integration points
It matches `riscv,sbi-mpxy-mbox` or ACPI `RSCV0005`. RPMI clients use mailbox messages defined in `linux/mailbox/riscv-rpmi-message.h`. MSI write callbacks program MPXY MSI attributes back through SBI.

## Risks
The driver is intentionally singleton through `mpxy_shmem_init_done`. Per-CPU shared memory is not cleaned up on CPU power-down to support IRQ migration, which is a lifecycle tradeoff. The notification parsing loop condition appears delicate and must match event record sizing. Only RPMI protocol messages are supported; other protocol IDs return `-EOPNOTSUPP`.

## Test/build signals
Signals include SBI extension probing, shared-memory allocation on online CPUs, channel ID/attribute discovery, RPMI attribute responses, SBI send calls returning expected errors/data, optional MSI allocation and IRQ-thread notification delivery, firmware xlate by channel/protocol, and mailbox registration log with channel count.
