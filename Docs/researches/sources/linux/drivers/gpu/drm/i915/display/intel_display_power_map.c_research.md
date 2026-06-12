# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_power_map.c

## Purpose

This file is the platform topology table for display power domains. It describes which power wells exist on each i915 display generation, which power domains each well backs, which hardware operation table controls each well, and how to allocate the runtime `power_wells` array for the selected platform.

## Important APIs/Data Structures

- `I915_DECL_PW_DOMAINS()` declares static domain lists for a power-well instance.
- `I915_PW_INSTANCES()` and `I915_PW()` describe one or more named instances sharing a descriptor.
- `struct i915_power_well_desc_list` groups descriptor arrays into enable/disable order.
- Static descriptor sets cover i9xx, i830, Haswell/Broadwell, Valleyview/Cherryview, Skylake/Broxton/Geminilake, Icelake/Tigerlake/Rocketlake/DG1, Xe_LPD, Xe_LPD+, Xe2 LPD, Xe3 LPD, and WCL.
- `intel_display_power_map_init()` selects the proper descriptor list and builds `power_domains->power_wells`.
- `intel_display_power_map_cleanup()` releases the allocated array.

## Control Flow

The top of the file defines macros that turn compact static lists into `struct i915_power_domain_list`, `struct i915_power_well_instance_list`, and descriptors. Each platform section builds a hierarchy: always-on roots, DC-off pseudo wells, pipe/transcoder wells, DDI IO wells, AUX wells, Type-C/TBT wells, PICA wells, and platform-specific variants. `__set_power_wells()` first counts all instances, allocates the runtime array, copies descriptor pointers and instance indexes, initializes each well's domain bitmap, and warns on duplicate explicit IDs. `intel_display_power_map_init()` chooses one descriptor list by display version and platform flags.

## Dependencies

The map depends on `intel_display_power_well.h` for descriptor and instance types plus operation-table symbols, `intel_display_power.h` for domain values, display platform/version helpers from display core/types headers, and register index constants from display register headers and Valleyview IOSF definitions.

## Integration Points

`intel_power_domains_init()` calls this file to create the mapping used by every later get/put. `intel_display_power.c` iterates the generated wells to enable or disable domains in forward/reverse order. `lookup_power_well()` relies on explicit IDs assigned here for wells that are accessed directly, such as `SKL_DISP_DC_OFF`, `SKL_DISP_PW_1`, `SKL_DISP_PW_2`, `ICL_DISP_PW_3`, `TGL_DISP_PW_TC_COLD_OFF`, and DPIO common wells.

## Risks

The descriptor order is operational, not cosmetic: enable order is low to high index and disable order is reversed. Incorrect domain membership can power down hardware still in use or keep wells on indefinitely. Zero-length domain lists mean all domains, while `NULL` means none; mixing those up is severe. New explicit power-well IDs must be unique and fit in the local duplicate-check bitset. Platform selection order must handle special cases before broader display-version checks.

## Test/Build Signals

Build signal comes from descriptor initializers matching `struct i915_power_well_desc` and operation symbols declared in the header. Runtime signal includes correct `power_well_count`, expected names in `intel_display_power_debug()`, no duplicate-ID warnings, and balanced refcount/domain-count verification under runtime PM debug. Platform smoke tests should cover at least one old always-on platform, one Gen9 DC-off platform, one Type-C/TBT platform, and one Xe_LPD+ or newer PICA/AUX topology.
