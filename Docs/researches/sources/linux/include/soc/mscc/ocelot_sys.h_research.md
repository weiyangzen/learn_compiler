# Research: sources/linux/include/soc/mscc/ocelot_sys.h

## Purpose
This header defines register field helpers for the Ocelot SYS block. The SYS block provides system-level counters, front-port mode, frame aging, statistics selection/clearing, pause flow control, memory manager status, event reporting, PTP TX timestamp status, timestamp extraction, and RAM initialization flags.

## Important APIs/Data Structures
The interface consists of macros such as `SYS_COUNT_RX_OCTETS_RSZ`, `SYS_FRONT_PORT_MODE_HDX_MODE`, `SYS_FRM_AGING_*`, `SYS_STAT_CFG_*`, `SYS_MAC_FC_CFG_*`, `SYS_MMGT_*`, `SYS_EVENTS_*`, `SYS_PTP_STATUS_*`, `SYS_PTP_TXSTAMP_*`, `SYS_PTP_NXT_PTP_NXT`, `SYS_PTP_CFG_*`, and `SYS_RAM_INIT_*`. Field macros follow the value/mask/extractor pattern used across Ocelot headers.

## Control Flow
There is no executable flow. Drivers use these definitions to select statistic views, clear counters, configure pause behavior, read memory manager status, consume PTP TX timestamp FIFO entries, and initialize RAM hooks.

## Dependencies
The file relies on `BIT()` and `GENMASK()` definitions being available from included kernel headers in consumers. It has no direct include dependencies.

## Integration Points
It integrates with switch statistics, pause frame control, PTP timestamping declared in `ocelot_ptp.h`, port configuration from `ocelot_dev.h`, and broader Ocelot register-map accessors.

## Risks
PTP timestamp and statistic registers often require read/advance ordering; this header names fields but does not enforce those sequences. Misusing counter views or clear-shot masks can clear the wrong statistics. Pause and memory manager settings can affect all ports.

## Test/Build Signals
Build coverage comes from Ocelot system/statistics/PTP users. Functional signals include correct ethtool statistics, counter clear behavior, pause frame operation, PTP TX timestamp extraction, event reporting, and successful RAM initialization.
