# Research: sources/linux/include/linux/regulator/driver.h

## Purpose
This header defines the regulator provider API used by PMIC and power-controller drivers to register regulators with the core. It describes regulator operations, static descriptors, runtime configuration, IRQ/error helpers, and regmap-backed convenience functions.

## Important APIs/Data Structures
Important types include `enum regulator_status`, `enum regulator_detection_severity`, `struct regulator_ops`, `enum regulator_type`, `struct regulator_desc`, `struct regulator_config`, `struct regulator_err_state`, `struct regulator_irq_data`, `struct regulator_irq_desc`, `struct coupling_desc`, and `struct regulator_dev`. APIs include `regulator_register()`, `devm_regulator_register()`, `regulator_unregister()`, notifier calls, IRQ helper registration/cancel, driver-data accessors, voltage mapping/listing helpers, regmap enable/voltage/current/bypass/ramp helpers, and descriptor listing helpers.

## Control Flow
A provider fills a static `regulator_desc` with names, selectors, register fields, voltage/current tables, operations, and DT parse hooks. At probe time it supplies dynamic `regulator_config` and registers a `regulator_dev`. Consumer calls are routed through `regulator_ops` or generic helpers using descriptor regmap fields. IRQ helper paths map hardware events into regulator notifications and cached error flags.

## Dependencies
The header depends on the device model, notifier chains, linear ranges, consumer API definitions, wound/wait mutexes, regmap forward declarations, GPIO descriptors, module ownership, debugfs, delayed work, and regulator core implementation.

## Integration Points
It integrates provider drivers with the consumer API, machine constraints, Device Tree parsing, regmap, IRQ notifications, coupled regulator balancing, and suspend/resume regulator state management.

## Risks
Descriptor fields must match hardware exactly; wrong selector masks, enable polarity, voltage tables, or ramp values can misprogram power rails. `regulator_dev` is marked core-private, so direct provider access risks locking and lifetime bugs. IRQ helpers require complete error/notification mapping to avoid missed hardware protection events.

## Test/Build Signals
Build signals include provider drivers compiling with `CONFIG_REGULATOR` and regmap-backed helpers. Runtime signals include registration success, consumer voltage/current operations, enable count behavior, regmap read/write correctness, notification delivery, IRQ recovery/fatal handling, and suspend/resume rail state tests.
