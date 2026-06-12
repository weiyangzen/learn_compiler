# Research: sources/linux/include/linux/usb/cdc_ncm.h

## Purpose
This header declares CDC NCM/MBIM networking constants, context state, and helper APIs for USB network drivers.

## Important APIs/Data Structures
Constants define NCM/MBIM alternate settings, NTB sizes, datagram limits, timer intervals, and driver flags. `struct cdc_ncm_ctx` stores parsed descriptors, control/data interfaces, transmit aggregation state, timers, locks, sequence numbers, sizing parameters, and statistics. APIs cover altsetting selection, MTU change, bind/unbind, TX frame fill/fixup, and RX NTB/NDP verification.

## Control Flow
Bind parses descriptors and initializes context. TX paths aggregate datagrams into NTBs with timer and size thresholds. RX paths verify NTH/NDP structures and split received datagrams.

## Dependencies
It relies on USB CDC UAPI structures, usbnet, sk_buffs, hrtimers, tasklets, spinlocks, atomics, and timing constants from including contexts.

## Integration Points
USB NCM and MBIM network drivers use these helpers to share framing and parsing logic.

## Risks
Malformed NTB/NDP offsets, sequence handling, timer aggregation, and altsetting toggles can break networking or expose parser bugs.

## Test/Build Signals
Signals include usbnet CDC NCM/MBIM builds, MTU tests, RX verification tests, throughput tests, and device initialization across alternate settings.
