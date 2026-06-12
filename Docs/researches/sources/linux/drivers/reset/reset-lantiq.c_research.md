# Research: sources/linux/drivers/reset/reset-lantiq.c

## Purpose
This file implements the Lantiq/Intel XWAY RCU reset controller.

## Important APIs/data structures
`struct lantiq_rcu_reset_priv` stores the reset and status offsets, regmap, and reset-controller device. Reset specifiers use two cells: a set bit and a status bit. `lantiq_rcu_reset_ops` supports assert, deassert, reset, and status.

## Control flow
Probe parses the compatible-specific register offsets, obtains the parent syscon regmap, sets two-cell translation, exposes 32 reset bits, and registers the controller. Assert/deassert update the reset offset and poll status until it matches the requested state. Reset performs assert then deassert.

## Dependencies
The driver depends on OF, platform bus, syscon/regmap, polling helpers, and reset-controller APIs.

## Integration points
OF compatibles are `lantiq,danube-reset` and `lantiq,xrx200-reset`. Consumers provide set/status bit pairs.

## Risks
Reset and status bits may differ, so device-tree specifiers must be correct. Timeout handling is central because reset operations wait for status convergence.

## Test/build signals
Built by `CONFIG_RESET_LANTIQ`. Probe success requires a parent syscon regmap and known compatible register offsets.
