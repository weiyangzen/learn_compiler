# Research: sources/linux/include/linux/mfd/si476x-reports.h

## Purpose
This header defines SI476x status/report payload structures returned by radio, RDS, AFC, AGC, and block-count commands.

## Important APIs and Data Structures
The dominant symbol family is `SI476X_FMAGC` across 154 lines. Representative macros/constants: none declared in this header. Enums and enum-style groups: `si476x_fmagc`. Representative enum values: `SI476X_FMAGC_10K_OHM`, `SI476X_FMAGC_800_OHM`, `SI476X_FMAGC_400_OHM`, `SI476X_FMAGC_200_OHM`, `SI476X_FMAGC_100_OHM`, `SI476X_FMAGC_50_OHM`, `SI476X_FMAGC_25_OHM`, `SI476X_FMAGC_12P5_OHM`, `SI476X_FMAGC_6P25_OHM`. Defined structs: `si476x_rsq_status_report`, `si476x_acf_status_report`, `si476x_agc_status_report`, `si476x_rds_blockcount_report`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It references kernel-facing types such as `si476x_rsq_status`.

## Integration Points
Integration points include the SI476x I2C core, MFD radio/codec cells, V4L2 radio interfaces, RDS FIFO/report handling, GPIO reset, regulators, and board pinmux/power-up data.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Command serialization, power-state tracking, and report packing must match the chip firmware revision; otherwise radio operations can hang or decode stale data.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; radio command tests validate power-up, tune/seek completion, and report decoding.
