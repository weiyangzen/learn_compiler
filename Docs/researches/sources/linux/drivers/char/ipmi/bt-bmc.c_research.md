# Research: sources/linux/drivers/char/ipmi/bt-bmc.c

## Purpose
Implements the BMC-side userspace-facing interface for an IPMI BT (Block Transfer) controller, primarily for Aspeed SoCs. It exposes the BT mailbox as a misc character device, allowing a BMC userspace daemon to read host requests and write BT responses.

## Important APIs/Data Structures
- `struct bt_bmc`: MMIO base, IRQ, wait queue, fallback poll timer, mutex, embedded miscdevice.
- Register helpers such as `clr_rd_ptr()`, `clr_wr_ptr()`, `set_b_busy()`, `set_b2h_atn()`, `set_sms_atn()`.
- File ops:
  - `bt_bmc_read()`: waits for `H2B_ATN`, claims B-busy, drains one BT request frame.
  - `bt_bmc_write()`: waits until host and BMC are not busy, writes a BT response frame, and asserts `B2H_ATN`.
  - `bt_bmc_ioctl()`: currently only `BT_BMC_IOCTL_SMS_ATN`.
- `bt_bmc_irq()` and `poll_timer()`: wake sleeping readers/writers.

## Control Flow
- Probe allocates state, maps registers, registers miscdevice `ipmi-bt-host`, configures IRQs if available or starts a polling timer otherwise, programs BT control register `BT_CR0`, and clears B-busy.
- `open` enforces single-open behavior via global `open_count`.
- Read blocks on host attention, clears `H2B_ATN`, reads the length-prefixed BT request, and returns it to userspace.
- Write blocks until the host is not busy and no outstanding BMC-to-host attention exists, writes the response bytes, then asserts `B2H_ATN`.
- Remove deregisters the miscdevice and stops the polling timer if used.

## Dependencies
- Platform bus, OF matches for Aspeed SoCs, miscdevice subsystem, wait queues, timers, IRQs, MMIO helpers.

## Integration Points
- Device node is exposed through the miscdevice, making this a bridge between kernel BT hardware and a BMC userspace service.
- Uses Linux BT BMC ioctl definitions from `linux/bt-bmc.h`.

## Risks
- `open_count` is global, not per-device, so one instance can block all others.
- Read/write framing trusts the BT length byte and caller-supplied count, so truncation behavior depends on userspace sizing.
- The fallback poll timer wakes every 500 ms, which can add latency compared with IRQ mode.

## Test/Build Signals
- Probe logs `Found bt bmc device` and whether IRQ or timer mode is used.
- Functional testing should cover single-open enforcement, host-to-BMC reads, BMC-to-host writes, and IRQ versus poll fallback.
