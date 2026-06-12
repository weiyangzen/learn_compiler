# Research: sources/linux/drivers/media/cec/platform/sti/stih-cec.c

## Purpose
This file implements the STIH4xx platform CEC driver. It configures STIH CEC timing/register arrays, registers a CEC adapter, and reports interrupt-driven transmit and receive events.

## Important APIs/Data Structures
`struct stih_cec` holds the CEC adapter, device, clock, MMIO base, IRQ status, and notifier. Adapter callbacks are `stih_cec_adap_enable`, `stih_cec_adap_log_addr`, and `stih_cec_adap_transmit`. Register definitions cover clock divisor, control, IRQ, status, TX/RX array, address table, timing, and error-status fields.

## Control Flow
Probe parses the HDMI phandle, allocates state, maps registers, requests a threaded IRQ, gets the `cec-clk`, allocates/registers the adapter, and registers the notifier. Enable programs the CEC clock divisor, timeout/pulse thresholds, array controls, transceiver control, clears status/address table, and enables TX/RX/error interrupts. Transmit writes bytes to TX data registers and starts array transmission. The hard IRQ snapshots and clears status, then the thread calls TX or RX completion helpers.

## Dependencies
It depends on platform/OF probing, clock framework, MMIO, threaded IRQs, CEC framework APIs, and `cec-notifier`. Hardware timing constants are local to this file.

## Integration Points
The OF compatible is `st,stih-cec`. The adapter is named `stih-cec` and registers with connector-info capability through the parsed HDMI notifier.

## Risks
The driver always wakes the IRQ thread after reading status, so bogus status values may cause extra work. RX errors are discarded silently. Logical address programming ORs new addresses into the table until invalid clears all. Timing constants are fixed to the hardware expectations.

## Test/Build Signals
Build succeeds when `CONFIG_CEC_STI` compiles this file. Runtime signals include adapter registration, valid clock rate/divisor behavior, correct TX NACK/error/arbitration reporting, and RX messages observed through CEC tools.
