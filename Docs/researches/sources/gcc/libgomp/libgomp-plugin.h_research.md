# Research: sources/gcc/libgomp/libgomp-plugin.h

## Purpose
`libgomp-plugin.h` defines the plugin ABI between `libgomp` and accelerator/offload plugins. It specifies capability flags, device types, helper entry points exported by `libgomp`, and the full set of `GOMP_OFFLOAD_*` functions that plugins must provide.

## Important APIs/Data Structures
- Capability and target enums: `GOMP_OFFLOAD_CAP_*`, `enum offload_target_type`.
- OpenACC async types: opaque `struct goacc_asyncqueue`, `struct goacc_asyncqueue_list`, typedefs `goacc_aq` and `goacc_aq_list`.
- Property/interop containers: `enum goacc_property`, `union goacc_property_value`, `struct addr_pair`, optional `struct interop_obj_t`, and `enum gomp_interop_flag`.
- Symbol-name macros shared with device code: `GOMP_ADDITIONAL_ICVS`, `GOMP_INDIRECT_ADDR_MAP`, `GOMP_INDIRECT_ADDR_HMAP`.
- `libgomp`-provided helper exports such as `GOMP_PLUGIN_malloc`, `GOMP_PLUGIN_debug`, and `GOMP_PLUGIN_target_rev`.
- Plugin-required hooks: device discovery, image loading, allocation, copies, execution, async OpenACC support, and interop accessors.

## Control Flow
- This is primarily a declaration header, so runtime control flow lives in the plugin and core implementations rather than here.
- The only inline logic is preprocessor gating: if `_LIBGOMP_PLUGIN_INCLUDE` is set, the header also pulls in OpenMP lock and interop definitions from `omp.h.in`.

## Dependencies
- Depends on standard integer/boolean headers.
- Must stay synchronized with `gomp-constants.h`, `openacc.h`, `openacc.f90`, and the `libgomp` core's plugin-loading expectations.

## Integration Points
- Included by both `libgomp` core code and plugin shared libraries.
- `struct gomp_device_descr` in `libgomp.h` stores function pointers whose types are taken directly from these declarations.
- The comments explicitly call out compatibility obligations for indirect-address maps and interop definitions.

## Risks
- This is a hard ABI boundary; even small enum, struct, or prototype drift can break binary plugin compatibility.
- Several comments note "keep in sync" requirements with other headers and generated interfaces, which is a maintenance hotspot.
- Optional inclusion of OpenMP interop types means plugin builds must define the right preprocessor environment.

## Test/Build Signals
- Header-only contract, so verification comes from successful plugin compilation and runtime loading.
- Capability flags, target-type enums, and interop accessors are good compatibility checkpoints.
- The presence of both current and backward-compatibility map symbols is a strong signal that ABI stability is an explicit concern here.
