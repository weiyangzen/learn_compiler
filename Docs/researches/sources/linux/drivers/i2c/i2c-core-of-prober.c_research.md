# Research: sources/linux/drivers/i2c/i2c-core-of-prober.c

## Purpose

This file implements an OF component prober for boards that list multiple possible drop-in I2C parts in the device tree. It probes disabled or `fail-needs-probe` alternatives on one I2C bus, enables the one that responds, and provides a simple resource helper for regulators and GPIOs.

## Important APIs/Data Structures

- `i2c_of_probe_component` is the exported entry point in the `I2C_OF_PROBER` namespace.
- `struct i2c_of_probe_cfg` supplies the component `type` and optional `struct i2c_of_probe_ops` callbacks.
- `struct i2c_of_probe_simple_ctx` and simple helper callbacks manage an optional regulator, optional GPIO, and power-on delay.
- Internal helpers include `i2c_of_probe_get_i2c_node`, `i2c_of_probe_enable_node`, regulator/GPIO get/put routines, and enable/cleanup callbacks.
- The code uses `of_changeset` to update a matching node's `status` property to `okay`.

## Control Flow

- `i2c_of_probe_component` locates the first node with the requested type name, verifies its parent is an available `i2c` node, and exits early if any matching child is already available.
- It obtains the adapter for the I2C node, then calls optional `ops->enable` to power or reset the candidate devices before probing.
- For each child node with the requested prefix, it reads `reg` and issues an SMBus byte read to that address.
- The first responding device triggers optional `cleanup_early`, an OF changeset that enables the node, and then normal cleanup.
- Resource helpers acquire optional regulator/GPIO properties from candidate nodes, assert or deassert them around probing, and release resources after probing.

## Dependencies

- OF node traversal, node-prefix iteration, and dynamic changesets.
- I2C adapter lookup via `of_get_i2c_adapter_by_node` and probing via `i2c_smbus_xfer`.
- Regulator and GPIO consumer APIs for the simple prober path.
- Sleepable process context, because probing can enable regulators, sleep after power-on, and perform I2C transfers.

## Integration Points

- Board-specific or parent drivers call `i2c_of_probe_component` from their probe paths before ordinary OF population binds the selected child.
- The enabled node is expected to be consumed by the standard OF I2C registration flow in `i2c-core-of.c` and adapter registration in `i2c-core-base.c`.
- The operation callbacks let platform code model shared power rails or reset lines without every candidate driver fighting for resources.

## Risks

- The implementation assumes all nodes with the requested type prefix are the probe candidates and that only one real component exists.
- It explicitly does not support I2C muxes, so candidate parts behind muxes are outside its model.
- A simple SMBus byte read is a coarse presence test; devices that NACK that access pattern may be missed.
- Applied changesets are intentionally retained for the lifetime of the change, so ownership is different from typical short-lived allocations.
- Resource callbacks must leave hardware in a state that allows normal driver probing after the selected node is enabled.

## Test/Build Signals

- Build signal: the file depends on `linux/i2c-of-prober.h`, OF changesets, GPIO, and regulator APIs.
- Probe success signal: exactly one candidate node changes to `status = "okay"` after a responding address is found.
- Deferred-probe signal: missing adapter or resources should return `-EPROBE_DEFER` through `dev_err_probe` paths.
- Negative test signal: an already-enabled candidate type should cause a no-op return of 0.
