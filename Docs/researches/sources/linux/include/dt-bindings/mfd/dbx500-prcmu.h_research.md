# Research: sources/linux/include/dt-bindings/mfd/dbx500-prcmu.h

## Purpose
Defines clock identifiers for ST-Ericsson DBx500 PRCMU bindings.

## Important APIs/Data Structures
The public API is a dense set of `PRCMU_*CLK` clock IDs for ARM, peripheral, multimedia, DSI, LCD, PLL, RTC, and system clocks, along with `PRCMU_NUM_REG_CLOCKS` and `PRCMU_NUM_CLKS` bounds.

## Control Flow
DTS clock specifiers carry these IDs to the PRCMU clock provider; clock consumers request by index and the driver maps IDs to firmware or register-backed clock controls.

## Dependencies
Self-contained; depends on DBx500/DBx540 PRCMU clock inventory and shared clock-provider binding semantics.

## Integration Points
Integrated by DBx500 board DTS files, PRCMU MFD/clock drivers, display/DSI, multimedia, storage, and peripheral clock consumers.

## Risks
Some IDs intentionally alias for DBx540-only variants, such as pairs sharing the same numeric value. Consumers must use constants appropriate to the SoC variant and stay within `PRCMU_NUM_CLKS`.

## Test/Build Signals
Signals include clock-provider registration, successful consumer clock lookups, and peripheral probe success without missing-clock or wrong-rate failures.
