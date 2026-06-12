# Research: sources/linux/drivers/media/platform/synopsys/hdmirx/snps_hdmirx_cec.c

## Purpose
This file implements HDMI CEC support for the Synopsys HDMI receiver. It registers a Linux CEC adapter, maps CEC adapter operations to HDMI RX MMIO through callbacks supplied by the main driver, handles CEC interrupts, and reports transmit/receive results to the CEC core.

## Important APIs/Data Structures
The implementation uses `struct hdmirx_cec` from the companion header. It stores the parent HDMI RX pointer, register callbacks, CEC adapter, IRQ, logical address bitmap, RX message buffer, TX status, and completion flags for IRQ-thread handoff.

The `cec_adap_ops` are `hdmirx_cec_enable()`, `hdmirx_cec_log_addr()`, and `hdmirx_cec_transmit()`. Register access is wrapped by `hdmirx_cec_read()`, `hdmirx_cec_write()`, and `hdmirx_cec_update_bits()`.

## Control Flow
Registration allocates `struct hdmirx_cec`, enables the CEC block, enables automatic RX ACK, clears TX count and interrupt state, allocates a CEC adapter with default and monitor capabilities, requests a threaded IRQ, registers the adapter, enables CEC interrupts, and enables the IRQ.

Transmit packs the CEC message bytes into 32-bit TX data registers, writes the byte count, and starts transmission through `CEC_TX_CONTROL`. The hard IRQ reads and clears interrupt status, detects TX line error, done, NACK, arbitration lost, and RX end-of-message conditions. TX status or RX message state is stored and the threaded handler calls `cec_transmit_attempt_done()` or `cec_received_msg()`.

Enable/disable controls mask interrupts, clears state, optionally calls parent callbacks, enables the global CEC bit, and resets logical addresses. Unregister disables the IRQ and unregisters the adapter.

## Dependencies
This file depends on the Linux CEC framework, IRQ APIs, register definitions in `snps_hdmirx.h`, and callback plumbing declared in `snps_hdmirx_cec.h`. It relies on the main HDMI RX driver for actual MMIO access and parent device lifetime.

## Integration Points
The main driver calls `snps_hdmirx_cec_register()` after video-node registration and calls `snps_hdmirx_cec_unregister()` during removal. EDID writes in the main driver update the CEC physical address on this adapter. The CEC IRQ is a named platform IRQ supplied by firmware.

## Risks
IRQ hard/ threaded coordination depends on `tx_done`, `rx_done`, memory barriers, and a single stored `rx_msg`; unexpected interrupt bursts could overwrite state before the threaded handler consumes it. The adapter is enabled during registration and again through adapter enable paths, so register state must tolerate repeated CEC enablement. RX lock handling returns early if the hardware buffer is locked, which may leave an event unreported.

## Test/Build Signals
Build signals include successful linkage with `snps_hdmirx.c` through the composite Kbuild object. Runtime tests should check CEC adapter creation, logical address programming, physical address update from EDID, ping/transmit success, NACK/error reporting, RX message delivery, suspend/resume IRQ behavior through the parent, and adapter unregister during driver removal.
