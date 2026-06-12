# Research: sources/linux/drivers/net/dsa/microchip/ksz_ptp_reg.h

## Purpose
`ksz_ptp_reg.h` defines PTP-related register offsets, bit masks, field masks, and message indexes used by the KSZ PTP implementation. It is a register contract header for PHC control, trigger output, interrupt status, GPIO routing, and per-port timestamp registers.

## Important APIs/Data Structures
- Global LED/GPIO routing registers: `REG_SW_GLOBAL_LED_OVR__4`, `REG_SW_GLOBAL_LED_SRC__4`, and LED override/source bits.
- PTP clock control bits: `PTP_STEP_ADJ`, `PTP_STEP_DIR`, `PTP_READ_TIME`, `PTP_LOAD_TIME`, `PTP_CLK_ADJ_ENABLE`, `PTP_CLK_ENABLE`, and `PTP_CLK_RESET`.
- RTC and rate registers/fields: `PTP_RTC_SUB_NANOSEC_M`, `PTP_SUBNANOSEC_M`, `PTP_RATE_DIR`, `PTP_TMP_RATE_ENABLE`, and rate-duration offsets.
- Message configuration bits: `PTP_802_1AS`, `PTP_ENABLE`, Ethernet/IPv4/IPv6 enables, `PTP_TC_P2P`, `PTP_MASTER`, and `PTP_1STEP`.
- Trigger output unit fields for unit index, status, interrupts, target time, trigger control, cycle width/count, iterate time, and pulse width.
- Per-port timestamp registers for RX/TX delay/asym delay and TX timestamp capture: sync, xdelay request, and pdelay response.
- Message indexes `KSZ_SYNC_MSG`, `KSZ_XDREQ_MSG`, and `KSZ_PDRES_MSG` align software arrays with interrupt bits and timestamp registers.

## Control Flow
The header has no executable control flow. `ksz_ptp.c` writes and reads these constants while registering the clock, programming perout, enabling hardware timestamping, adjusting PHC time/rate, and handling per-port PTP timestamp interrupts.

## Dependencies
- Uses kernel `BIT()` and `GENMASK()` macros expected to be available through including C files.
- Register offsets assume the common `ksz_read*`, `ksz_write*`, `ksz_rmw*`, and port-relative address helpers in `ksz_common.h`.

## Integration Points
- Included directly by `ksz_ptp.c`.
- Per-port offsets are passed through `dev_ops->get_port_addr()` during PTP IRQ setup.
- Global offsets are used directly for PHC and TOU programming.

## Risks
- Field-width mistakes can cause invalid PHC adjustment, perout timing, or interrupt clearing.
- Message index ordering must match `ksz_ptp_msg_irq_setup()` arrays and interrupt bit positions.
- Some registers are 16-bit and others 32-bit; using the wrong accessor width can corrupt adjacent state or fail silently.
- LED/GPIO routing bits are LAN937x-sensitive and can affect board-visible pins beyond PTP clock behavior.

## Test/Build Signals
- Build catches missing macro dependencies only indirectly through `ksz_ptp.c`.
- Runtime PTP tests validate this header: PHC enable, time read/write, frequency adjust, perout pulse generation, and TX timestamp IRQs all depend on these offsets and masks.
