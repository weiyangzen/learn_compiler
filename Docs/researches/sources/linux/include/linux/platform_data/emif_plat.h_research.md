# Research: sources/linux/include/linux/platform_data/emif_plat.h

## Purpose
This header defines TI EMIF platform data for external memory-interface configuration. It captures DDR device information, low-power policy, timing tables, IP revision, PHY type, and hardware capabilities.

## Important APIs/data structures
- Low-power mode constants cover disabled, clock stop, self-refresh, and power-down settings.
- Hardware/IP constants include `EMIF_HW_CAPS_LL_INTERFACE`, `EMIF_4D`, `EMIF_4D5`, `EMIF_PHY_TYPE_ATTILAPHY`, and `EMIF_PHY_TYPE_INTELLIPHY`.
- Custom-config mask bits select low-power mode, temperature-alert polling interval, and extended-temperature behavior.
- `struct ddr_device_info` stores DDR device-level information including density, IO width, type, bank/row/column fields, CS count, calibration resistors per CS, and manufacturer string.
- `struct emif_custom_configs` carries low-power mode/timeouts, frequency threshold, and temperature-alert polling interval.
- `struct emif_platform_data` points to DDR device info, LPDDR2 timing and min-tck data, custom configs, plus capability, IP revision, and PHY type fields.

## Control flow
Platform code supplies memory-device identity and timing policy before EMIF driver initialization. The driver programs timings, low-power policy, temperature polling, and PHY/IP-specific behavior based on the supplied structures and mask bits.

## Dependencies
The C-only definitions are guarded by `#ifndef __ASSEMBLY__`. The header references LPDDR2 timing/minimum-cycle structures that must be declared by included memory timing headers in consumers.

## Integration points
OMAP/TI SoC platform setup, EMIF driver initialization, DDR timing tables, and power-management policy integrate through `struct emif_platform_data`.

## Risks
Memory timing and geometry fields are hardware-critical; wrong values can cause memory corruption or boot failure. Custom low-power timeouts trade latency against power and must match operating frequencies. Assembly users only see constants, not C structs.

## Test/build signals
Build signals include EMIF driver compilation with LPDDR2 timing type visibility. Runtime validation includes memory stability tests, suspend/resume, temperature-alert polling, and behavior across DDR frequency/OPP changes.
