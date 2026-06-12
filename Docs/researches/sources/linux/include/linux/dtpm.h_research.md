# Research: sources/linux/include/linux/dtpm.h

## Purpose
This header defines the Dynamic Thermal Power Management hierarchy API built on top of the powercap framework.

## Important APIs/data structures
- `struct dtpm` embeds a `powercap_zone` and tracks parent/children/sibling links, operations, flags, power limits, min/max power, and weight.
- `struct dtpm_ops` supplies set/get/update power callbacks and release handling.
- `struct dtpm_subsys_ops` describes subsystem initialization, exit, and device-tree setup.
- `enum DTPM_NODE_TYPE` and `struct dtpm_node` describe virtual versus device-tree hierarchy nodes.
- APIs include `to_dtpm()`, `dtpm_update_power()`, `dtpm_release_zone()`, `dtpm_init()`, `dtpm_unregister()`, `dtpm_register()`, `dtpm_create_hierarchy()`, and `dtpm_destroy_hierarchy()`.

## Control flow
Subsystems initialize DTPM objects with callbacks, register them under a parent to form a hierarchy, update power values through `dtpm_update_power()`, and destroy/unregister zones during teardown. Device-tree based setup uses a match table to create the hierarchy.

## Dependencies
The header depends on `linux/powercap.h`, list infrastructure through embedded fields, and device-tree match/node types in function declarations.

## Integration points
It integrates thermal/power-management subsystems with the generic powercap zone interface and optional device-tree topology construction.

## Risks
Hierarchy ownership and unregister ordering are important because each node has parent/child/sibling links and embedded powercap state. Power values are in micro-watts by callback naming, so unit mismatches can produce bad constraints.

## Test/build signals
Build coverage comes from DTPM subsystem providers. Runtime signals include created powercap zones, correct parent-child hierarchy, updated power limits, and clean hierarchy destruction.
