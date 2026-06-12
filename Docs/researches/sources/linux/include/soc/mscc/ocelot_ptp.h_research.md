# Research: sources/linux/include/soc/mscc/ocelot_ptp.h

## Purpose
This header declares the Ocelot Precision Time Protocol support interface and defines register field helpers for PTP pin actions, clock enablement, and clock adjustment control. It bridges the Ocelot switch core with Linux's PTP clock framework.

## Important APIs/Data Structures
Important constants include `OCELOT_MAX_PTP_ID`, `OCELOT_PTP_FIFO_SIZE`, the PTP pin register stride macros, `PTP_PIN_CFG_*`, `PTP_CFG_MISC_PTP_EN`, `PTP_CFG_CLK_ADJ_CFG_*`, and `PTP_CFG_CLK_ADJ_FREQ_NS`. The anonymous enum defines pin actions: idle, load, save, clock, delta, nosync, and sync. Function declarations expose `ocelot_ptp_gettime64`, `ocelot_ptp_settime64`, `ocelot_ptp_adjtime`, `ocelot_ptp_adjfine`, `ocelot_ptp_verify`, `ocelot_ptp_enable`, `ocelot_init_timestamp`, and `ocelot_deinit_timestamp`.

## Control Flow
PTP core callbacks call the declared functions to read/set/adjust time, verify pin assignments, and enable requested PTP features. Initialization registers timestamping against an `struct ocelot`; deinitialization tears it down.

## Dependencies
It includes `<linux/ptp_clock_kernel.h>` for PTP callback types and `<soc/mscc/ocelot.h>` for `struct ocelot`. It also uses `BIT()` through kernel headers.

## Integration Points
The header is consumed by Ocelot switch drivers and timestamping code. It ties into Linux PTP clock registration, TX timestamp FIFO handling, PTP pin operations, and switch hardware registers also described by `ocelot_sys.h`.

## Risks
PTP correctness depends on precise register sequencing, timestamp FIFO handling, pin action selection, and adjustment math implemented elsewhere. The prototypes expose kernel framework callbacks, so signature drift would break builds quickly.

## Test/Build Signals
Build coverage requires PTP and Ocelot objects to compile together. Runtime signals include successful PTP clock registration, `gettime64`/`settime64` behavior, `adjtime` and `adjfine` accuracy, pin enable/verify results, and TX/RX timestamp tests.
