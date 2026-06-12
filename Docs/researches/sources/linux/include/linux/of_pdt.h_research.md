# Research: sources/linux/include/linux/of_pdt.h

## Purpose
Declares conversion helpers from Open Firmware PROM device tree data into Linux `device_node` objects for platforms using a PROM device tree.

## Important APIs/data structures
Types include `struct of_pdt_ops` for platform callbacks and node/allocation hooks. APIs include `of_pdt_build_devicetree`, `of_pdt_node_name`, and `of_pdt_is_compatible`.

## Control flow
Platform PROM code supplies callbacks for property access and sibling/child traversal; the PDT builder walks firmware nodes and constructs the Linux OF tree.

## Dependencies
Depends on `of.h`, platform firmware callbacks, and early allocation suitable for PROM-derived nodes.

## Integration points
Integrates legacy Open Firmware/PROM platforms with the generic Linux OF API used by later drivers.

## Risks
Firmware callback errors or wrong property lengths propagate into the constructed tree. The builder must preserve node names, compatibility strings, and hierarchy accurately.

## Test/build signals
Build signals are architecture PROM code compiling with `of_pdt_ops`. Runtime signals include a populated device tree from firmware and compatible matching against converted nodes.
