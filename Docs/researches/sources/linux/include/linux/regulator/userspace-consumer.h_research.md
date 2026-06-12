# Research: sources/linux/include/linux/regulator/userspace-consumer.h

## Purpose
This header defines platform data for the regulator userspace-consumer driver. It describes a named logical consumer line, its backing supplies, and initial switching policy.

## Important APIs/data structures
`struct regulator_userspace_consumer_data` contains `name`, `num_supplies`, `supplies`, `init_on`, and `no_autoswitch`. The `supplies` field points to an array of `struct regulator_bulk_data`, while the forward declaration covers `struct regulator_consumer_supply`.

## Control flow
The header has no executable flow. Driver probe code consumes this structure, bulk-gets the listed supplies, optionally enables them on initialization, and exposes userspace controls while honoring `no_autoswitch` if supported by the driver.

## Dependencies
It forward-declares `regulator_consumer_supply` but references `regulator_bulk_data` without defining it. Include context from regulator core headers is required by users that instantiate the structure.

## Integration points
It integrates with platform devices that expose regulator supplies to userspace for manual control. It also connects regulator bulk APIs with a named userspace-facing consumer.

## Risks
Incorrect supply arrays or counts can lead to missing regulators or invalid memory access in consumers. Enabling `init_on` affects boot-time power state, while `no_autoswitch` changes ownership expectations between kernel and userspace.

## Test/build signals
Build the userspace-consumer driver and platform data users. Runtime signals include correct device creation, expected initial enable state, successful bulk enable/disable operations, and no regulator leaks on driver removal.
