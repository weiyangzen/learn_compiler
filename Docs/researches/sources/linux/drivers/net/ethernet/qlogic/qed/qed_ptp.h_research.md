# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_ptp.h

## Purpose
`qed_ptp.h` declares the PTP operations table exported by the QED Ethernet implementation.

## Important APIs/Data Structures
- `extern const struct qed_eth_ptp_ops qed_ptp_ops_pass;` exposes PTP callbacks implemented in `qed_ptp.c`.
- The header has only include guards and the external declaration.

## Control Flow
There is no runtime control flow in this header.

## Dependencies
The declaration depends on `struct qed_eth_ptp_ops` being visible to translation units including this header through their existing QED Ethernet includes. The header itself does not include that type definition.

## Integration Points
Ethernet setup code can include this header to attach QED PTP callbacks. `qed_ptp.c` provides the actual object with filter, timestamp, clock, frequency-adjust, enable, and disable handlers.

## Risks
Because the type is not included here, include ordering matters for any new user of this header. A prototype mismatch would be caught at compile time only when both the type and definition are visible.

## Test/Build Signals
Compilation of modules that include `qed_ptp.h` and reference `qed_ptp_ops_pass` is the main signal. Link success confirms the definition in `qed_ptp.c` is present.
