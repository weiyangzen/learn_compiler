# Research: sources/linux/drivers/thermal/ti-soc-thermal/ti-bandgap.h

## Purpose
This header defines the shared data model and public helper API for TI bandgap thermal sensors. It abstracts SoC-specific register layouts and feature capabilities from the common driver.

## Important APIs/Data Structures
Core structures are `struct temp_sensor_registers`, `struct temp_sensor_data`, `struct temp_sensor_regval`, `struct ti_bandgap`, `struct ti_temp_sensor`, and `struct ti_bandgap_data`. Feature bits include TSHUT, TALERT, mode config, counters, power switch, clock control, freeze/history, errata, unreliable sensors, and continuous-mode-only. APIs include temperature, interval, trend, and per-sensor data accessors.

## Control Flow
The header defines no executable flow, but it shapes runtime behavior through feature flags checked by `TI_BANDGAP_HAS()`. Conditional extern declarations expose only descriptors enabled by Kconfig; otherwise the descriptor names become `NULL` macros.

## Dependencies
It depends on spinlocks, CPU PM, device/PM runtime types, clock/GPIO forward declarations, and Kconfig symbols controlling descriptor availability.

## Integration Points
All TI thermal data files populate these structures. `ti-bandgap.c` consumes them for hardware operations, and `ti-thermal-common.c` uses the accessor APIs to attach thermal framework state.

## Risks
The same structures represent multiple hardware generations, so unused fields may be zero; common code must gate every register access with the correct feature flag. Conditional `NULL` descriptor macros mean OF match entries must be guarded by matching config checks.

## Test/Build Signals
Build signals are clean compilation for all SoC combinations and no unresolved descriptor symbols. Runtime signals include successful use of feature gates and correct per-sensor private data storage.
