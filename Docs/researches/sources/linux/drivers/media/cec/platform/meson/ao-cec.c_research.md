# Research: sources/linux/drivers/media/cec/platform/meson/ao-cec.c

## Purpose
This file implements the older Amlogic Meson AO CEC controller driver for `meson-gx-ao-cec`. It exposes the hardware as a Linux CEC adapter, manages the core CEC clock, programs message timing registers, and handles TX/RX interrupts.

## Important APIs/Data Structures
`struct meson_ao_cec_device` stores the platform device, MMIO base, core clock, spinlock for indirect CEC register access, notifier, adapter, and RX message buffer. Low-level helpers `meson_ao_cec_read` and `meson_ao_cec_write` serialize access through `CEC_RW_REG` and use `meson_ao_cec_wait_busy`. The CEC adapter callbacks are `meson_ao_cec_adap_enable`, `meson_ao_cec_set_log_addr`, and `meson_ao_cec_transmit`.

## Control Flow
Probe parses the HDMI phandle, allocates the adapter, maps MMIO, requests a threaded IRQ, enables the `core` clock at `CEC_CLK_RATE`, registers a notifier, registers the adapter, and resets hardware. Enable masks interrupts, asserts reset, enables the gated clock, releases reset, clears TX/RX buffers, programs arbitration timings, then unmasks TX/RX interrupts. Transmit aborts a busy TX path if needed, writes message bytes and length, then requests current transmit. The IRQ top half wakes the thread when interrupt status is nonzero; the thread handles TX status, receives any completed RX message, acknowledges RX, and clears buffers.

## Dependencies
The driver depends on platform devices, OF matching, MMIO accessors, clocks, reset helpers, CEC core APIs, `cec-notifier`, spinlocks, delays, and threaded IRQs. It uses CEC framework constants for signal-free-time and message size.

## Integration Points
The OF compatible is `amlogic,meson-gx-ao-cec`. The adapter is named `meson_ao_cec`, is registered with connector info capability, and uses the HDMI notifier to track physical address/connector state. It shares the Meson platform CEC directory with the newer G12A driver.

## Risks
The hardware register interface is indirect and timeout-prone; failures propagate via a shared `ret` pointer pattern that stops later reads/writes. Adapter enable is responsible for clearing stale buffers, so missed reset/clear ordering can surface as bogus RX or stuck TX. Only one logical address is allocated even though the framework supports more.

## Test/Build Signals
Build signals are successful compilation with platform, CEC, notifier, clock, and OF support. Runtime checks include probe success, `clk_set_rate` success to 32768 Hz, interrupt-driven TX completion, valid RX delivery through `cec_received_msg`, and stable `cec-ctl` logical address setup.
