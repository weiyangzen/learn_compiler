# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.h

## Purpose

`dml21_wrapper.h` declares lifecycle APIs and supporting structures for the DML 2.1 wrapper. It covers context creation, destruction, copying, external SOC/IP debug parameters, and DC-facing mcache allocation output.

## Important APIs/Data Structures

- `dml21_create()`, `dml21_destroy()`, `dml21_copy()`, and `dml21_create_copy()` manage `struct dml2_context` allocation and duplication.
- `socbb_ip_params_external` packages externally supplied `dml2_ip_capabilities` and `dml2_soc_bb` for tool/debug construction.
- `dc_mcache_params` carries DML-decided mcache allocation status, dedicated-MALL requirements, plane0/plane1 cache counts, last-slice sharing flags, and per-plane x-offset boundaries.

## Control Flow

The header has no executable control flow. It declares wrapper lifecycle functions and defines the data structs needed by configuration and mcache allocation callbacks.

## Dependencies

It includes `os_types.h`, `dml_top_soc_parameter_types.h`, and `dml_top_display_cfg_types.h`. It forward-declares DC, DML2 configuration, DML context, and validation mode types. `dc_mcache_params` depends on `DML2_MAX_MCACHES`.

## Integration Points

The wrapper lifecycle APIs are called by DC state creation/copy/destruction paths. `socbb_ip_params_external` integrates tool-provided SOC/IP data with initialization when native SOC bounding-box construction is disabled. `dc_mcache_params` integrates DML mcache allocation with DC callbacks that allocate or program mcaches for planes.

## Risks

`dc_mcache_params` encodes multiple sharing rules and x-offset arrays. Consumers must interpret the final boundary element consistently because the comments describe wraparound behavior where the final element is useful for shifted assignments even though it lies at the surface boundary.

The lifecycle declarations do not expose ownership details; callers must pair create/destroy correctly and use copy helpers rather than raw context copies because the context contains internal pointers.

## Test/Build Signals

Build signals are successful compilation of wrapper implementation and callers. Runtime signals should confirm create/destroy do not leak, copied contexts preserve independent internal storage, external SOC/IP initialization works, and mcache allocation callbacks receive valid cache counts and x-offset arrays.
