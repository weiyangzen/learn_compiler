# Research: sources/linux/drivers/net/phy/mscc/mscc_ptp.h

## Purpose

This header defines the VSC85xx 1588/PTP register map, bit fields, analyzer flow constants, PHC clock constants, PTP action commands, and data structures used by `mscc_ptp.c`. It is the hardware-facing contract for timestamp CSR programming.

## Important APIs and Data Structures

- BIU access definitions such as `MSCC_PHY_TS_BIU_ADDR_CNTL`, `BIU_ADDR_EXE`, `BIU_ADDR_READ`, `BIU_BLK_ID()`, and timestamp CSR data registers support indirect access to ingress, egress, and processor timestamp blocks.
- PTP processor registers cover interface control, LTC load/save/adjust registers, predictors, local latency, FIFO control/data, rewriter control, calibration status, and interrupt mask/status.
- Analyzer/comparator macros define Ethernet, IP, MPLS, OAM/PTP, and PTP flow tables and field masks.
- `enum ptp_cmd` maps high-level timestamp actions to hardware commands: no-op, write full 1588 timestamp, write nanoseconds, or save to egress FIFO.
- `struct vsc85xx_ptphdr`, `struct vsc85xx_ts_fifo`, and `struct vsc85xx_ptp` are consumed directly by packet parsing, FIFO decoding, and PTP clock state management.

## Control Flow

The header has no executable control flow. Its definitions shape the initialization and hwtstamp flow in `mscc_ptp.c`: disable predictors, program LTC and FIFO registers, clear comparator flows, chain Ethernet/IP/PTP comparators, choose PTP action commands, enable analyzer channels, and service FIFO interrupts using the FIFO layout.

## Dependencies

The header assumes kernel bit helpers and PHY/PTP types are available through including files. `struct vsc85xx_ptp` references `struct phy_device`, `struct ptp_clock`, `struct ptp_clock_info`, `struct sk_buff_head`, and hwtstamp enum types. It is tightly coupled to `mscc_ptp.c` and the private state described in `mscc.h`.

## Integration Points

- `mscc_ptp.c` uses this header for all timestamp CSR addresses and packet/FIFO structures.
- `mscc_main.c` indirectly depends on the public PTP functions declared elsewhere that use these register definitions.
- The timestamping subsystem observes the capabilities represented by `struct vsc85xx_ptp` through the `mii_timestamper` callbacks initialized in `mscc_ptp.c`.

## Risks

- Many field macros mask only after shifting or accept raw values, so callers must use values that fit hardware fields.
- `struct vsc85xx_ts_fifo` uses a packed 48-bit seconds bitfield; layout must match the hardware FIFO byte order expected by `mscc_ptp.c`.
- `ANA_IP1_NXT_PROT_IP_MATCH1_PROT_MASK(x)` shifts by 15 while the corresponding mask is `GENMASK(15, 8)`, which deserves scrutiny when changing IP comparator programming.
- The header includes constants for more comparators and flows than the current implementation uses, increasing the chance of stale or untested definitions.

## Test and Build Signals

Compile signals come from `mscc_ptp.c` using these macros across PTP and timestamping configurations. Runtime signals include successful CSR access to the 1588 page, valid PTP version/interface setup, correct egress FIFO decoding, correct RX reserved-field nanosecond extraction, interrupt mask/status behavior, and hwtstamp mode transitions for L2 and L4 PTP.
