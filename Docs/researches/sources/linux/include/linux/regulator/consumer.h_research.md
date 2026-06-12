# Research: sources/linux/include/linux/regulator/consumer.h

## Purpose
This header defines the regulator consumer API used by device drivers to acquire, enable, disable, configure, and monitor power supplies. It is the client-facing half of the regulator framework.

## Important APIs/Data Structures
It defines regulator operating modes (`REGULATOR_MODE_FAST`, `NORMAL`, `IDLE`, `STANDBY`), error flags, `struct pre_voltage_change_data`, opaque `struct regulator`, and `struct regulator_bulk_data`. APIs include `regulator_get*()`, `devm_regulator_get*()`, enable/disable helpers, bulk get/enable/disable/free, voltage/current setters and getters, load and mode control, bypass, regmap/vsel accessors, notifier registration, suspend configuration, OF lookup helpers, and tolerance/triplet voltage helpers.

## Control Flow
Consumers acquire one or more supplies by name, optionally through device-managed helpers. They enable rails, set voltage/current/load/mode constraints, register for notifications, and release resources. Bulk helpers iterate over arrays of `struct regulator_bulk_data`. When `CONFIG_REGULATOR` is disabled, inline stubs return benign success for many operations or appropriate errors for unavailable queries.

## Dependencies
The header depends on errno helpers, suspend types, UAPI regulator event definitions from `<regulator/regulator.h>`, optional OF support, regmap forward declarations, and the regulator core implementation.

## Integration Points
It integrates with nearly every device driver that consumes power rails. It also connects to Device Tree supply lookup, notifier chains, PM suspend states, and regmap-backed hardware selector access.

## Risks
Drivers must handle optional regulators and disabled-framework stubs correctly. A successful no-op in a !REGULATOR build can hide missing hardware control, while voltage/current query stubs may return errors. Bulk sequences must unwind partial acquisition or enable failures.

## Test/Build Signals
Build signals include `CONFIG_REGULATOR=y/m/n` and OF/non-OF builds. Runtime signals include regulator lookup failures, enable count balancing, voltage/current constraint errors, notification delivery, suspend-state behavior, and correct cleanup through devm and bulk APIs.
