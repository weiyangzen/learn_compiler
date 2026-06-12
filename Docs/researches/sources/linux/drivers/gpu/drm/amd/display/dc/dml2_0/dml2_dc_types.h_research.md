# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_types.h

## Purpose

This header is the DML2 wrapper boundary for Display Core types. It includes the DC headers that define resources, core state, DSC, clock management, and private DC state structures needed by DML2 integration code.

## Important APIs/Data Structures

- It does not define new APIs or structs.
- It exposes external DC types through includes: pipe/resource types, `dc_state`, stream and plane state types, DSC types, and clock-manager types.

## Control Flow

There is no runtime control flow. The header only aggregates DC type includes behind a DML2-specific include guard.

## Dependencies

It includes `resource.h`, `core_types.h`, `dsc.h`, `clk_mgr.h`, and `dc_state_priv.h`. The file comment notes that these are externally defined DC types when building as part of DC and may be defined differently for standalone/unit-test builds.

## Integration Points

`dml2_internal_types.h` and `dml2_dc_resource_mgmt.h` include this header before using DC-facing types. It is the boundary that lets DML2 resource-management code operate on real DC structures.

## Risks

Because this header pulls in private DC state definitions, changes in DC internals can break DML2 integration code. It provides no abstraction of its own, so all downstream users are coupled to the included headers. Standalone builds must ensure compatible replacement definitions exist.

## Test/Build Signals

Successful DC-integrated and standalone/unit-test builds are the key signals. Include-order tests are useful because this wrapper must make the necessary DC types visible without requiring callers to include DC internals directly.
