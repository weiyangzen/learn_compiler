# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.h

## Purpose

`dpaa2-ptp.h` is the small shared declaration header for DPAA2 PTP support. It includes the QorIQ PTP and DPRTC command interfaces and declares the global PHC index and PTP clock pointer shared with Ethernet timestamping code.

## Important APIs and Data Structures

- `extern int dpaa2_phc_index` identifies the registered PTP hardware clock index, initialized to `-1` until `dpaa2-ptp.c` probes successfully.
- `extern struct ptp_qoriq *dpaa2_ptp` points to the active QorIQ PTP clock state and is used by Ethernet timestamp code for time reads and capability checks.
- The header includes `"dprtc.h"` and `"dprtc-cmd.h"` for DPRTC MC object control and `<linux/fsl/ptp_qoriq.h>` for the shared PTP implementation.

## Control Flow

The header has no executable control flow. `dpaa2-ptp.c` defines and updates the global state during DPRTC probe/remove. `dpaa2-eth.c` and `dpaa2-ethtool.c` observe the same globals to decide whether timestamping operations and ethtool timestamp reporting are available.

## Dependencies

Dependencies are limited to the QorIQ PTP header and local DPRTC command headers. The include guard is named `__RTC_H`, which is broader than the filename and should be considered if future headers introduce a similar guard.

## Integration Points

- Included by `dpaa2-ptp.c`.
- The same global symbols are also declared in `dpaa2-eth.h`, so Ethernet code can use them without including this header directly.
- Exported symbol definitions are in `dpaa2-eth.c` for `dpaa2_ptp` and `dpaa2-ethtool.c` for `dpaa2_phc_index`.

## Risks

- Shared global declarations create implicit coupling between the PTP driver and Ethernet driver; lifetime and module ordering must prevent stale pointer use.
- The generic include guard name may collide with unrelated RTC/PTP headers if included in unusual combinations.
- This header does not declare helper functions, so all synchronization and availability checks are the responsibility of consumers.

## Test and Build Signals

- Compile signals include consistent symbol declarations across `dpaa2-ptp.c`, `dpaa2-eth.c`, and `dpaa2-ethtool.c`.
- Runtime validation is indirect: PTP probe updates `dpaa2_phc_index` and `dpaa2_ptp`, Ethernet ethtool timestamp info reflects the PHC, and timestamp operations fail gracefully when the PTP driver is absent.
