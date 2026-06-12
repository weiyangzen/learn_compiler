# Research: sources/linux/include/soc/mscc/ocelot_qsys.h

## Purpose
This header defines Ocelot QSYS queueing and scheduling register fields. It covers port dequeue controls, queue statistics modes, EEE thresholds, external CPU queue mapping, hierarchical scheduler configuration, resource state, RED profiles, shaping rates, DWRR configuration, frame preemption, timed frame handling, and TAS gate scheduling parameters.

## Important APIs/Data Structures
The file is macro-only. Major groups include `QSYS_PORT_MODE_*`, `QSYS_STAT_CNT_CFG_*`, `QSYS_QMAP_*`, `QSYS_PREEMPTION_CFG_*`, `QSYS_CIR_CFG_*`, `QSYS_EIR_CFG_*`, `QSYS_SE_CFG_*`, `QSYS_SE_CONNECT_*`, `QSYS_HSCH_MISC_CFG_*`, `QSYS_TAG_CONFIG_*`, and TAS parameter/configuration macros. Size/stride macros such as `QSYS_CIR_CFG_GSZ` and `QSYS_SE_DWRR_CFG_RSZ` define layout for repeated hardware tables.

## Control Flow
There is no code flow in the header. Runtime flow is represented by hardware programming sequences: build queue/scheduler topology, set shaper rates and bursts, configure preemption or TAS, then enable queue dequeue and monitor status/resource counters.

## Dependencies
It depends on `BIT()` and `GENMASK()` being visible from includers. No direct includes are present.

## Integration Points
QSYS macros are used by switch QoS, traffic shaping, time-aware shaper, frame preemption, resource accounting, CPU extraction/injection queue configuration, and EEE paths. They interact with ANA classification and DEV port state because ingress classification and port link mode determine queueing behavior.

## Risks
Scheduling hardware is sensitive to index topology and units. Incorrect group stride, shaper rate, burst, or scheduler connection values can cause traffic starvation, excessive drops, or broken time-gated transmission. The macros do not validate queue counts or port capabilities.

## Test/Build Signals
Build signals are Ocelot QoS/TAS/preemption code compiling against these macros. Runtime signals include queue mapping, shaping rates, RED/drop behavior, TAS schedule changes, preemption configuration, resource counters, and traffic under mixed priority loads.
