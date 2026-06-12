# Research: sources/linux/arch/sparc/include/asm/mdesc.h

## Purpose
Defines the SPARC64 machine-description traversal API used to query and watch the sun4v machine description exported by firmware/hypervisor.

## Important APIs/Data Structures
- Handle lifecycle: `mdesc_grab()` and `mdesc_release()`.
- Traversal/property APIs: `mdesc_node_by_name`, `mdesc_get_property`, `mdesc_node_name`, `mdesc_next_arc`, `mdesc_arc_target`.
- Update/notifier API: `mdesc_update`, `mdesc_notifier_client`, `mdesc_register_notifier`.
- Convenience helpers: `mdesc_get_node`, `mdesc_get_node_info`, `mdesc_fill_in_cpu_data`, `mdesc_populate_present_mask`, `mdesc_get_page_sizes`, `sun4v_mdesc_init`.
- `union md_node_info` for `vdev_port` and `ds_port` interpretations.

## Control Flow
Callers bracket all machine-description access with `mdesc_grab()`/`mdesc_release()`, traverse nodes/arcs, inspect properties, and optionally register notifiers for add/remove events. Property pointers are only valid while the handle is held.

## Dependencies
- Includes Linux types, CPU masks, and PROM definitions.
- Semantically related to hypervisor machine-description retrieval.

## Integration Points
CPU topology discovery, virtual device enumeration, page-size capability detection, and hot-update handling on sun4v platforms use this API.

## Risks
Lifetime rules are explicit and easy to violate: property pointers become invalid after `mdesc_release()`. Dynamic update support also means callers must not cache raw pointers without copying data.

## Test/Build Signals
Build signal is successful compilation of SPARC64 platform enumeration code. Runtime signals are correct CPU/device discovery and stable handling of machine-description updates.
