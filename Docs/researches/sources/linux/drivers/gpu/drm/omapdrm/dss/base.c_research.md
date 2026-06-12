# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/base.c

## Purpose
Implements OMAP DSS device registration, component list registration, OF graph lookup, and DSS uninitialization helpers.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `omapdss_device_register`, `omapdss_device_unregister`, `omapdss_device_is_registered`, `list_for_each_entry`, `omapdss_device_put`, `omapdss_device_is_connected`, `omapdss_device_connect`, `omapdss_device_disconnect`, `omapdss_list_contains`, `omapdss_walk_device`, `for_each_endpoint_of_node`, `omapdss_gather_components`, `omapdss_component_is_loaded`, `omapdss_stack_is_ready`.
- Static tables/objects visible in this file: `omapdss_comp_list`.
- Struct types referenced: `dispc_device`, `dss_device`, `omap_dss_device`, `device_node`, `list_head`, `omapdss_comp_node`, `device`.

## Control Flow
- DSS devices are registered into a global list, component lists are built from OF graph relationships, and unregister paths remove the same list state.
- Lookup helpers walk registered DSS devices and OF endpoints to translate device-tree topology into runtime display objects.

## Dependencies
- Includes visible in this file: `linux/kernel.h`, `linux/list.h`, `linux/module.h`, `linux/mutex.h`, `linux/of.h`, `linux/of_graph.h`, `linux/platform_device.h`, `dss.h`, `omapdss.h`.
- Depends on DRM/OMAP display-subsystem device registration and OF graph/component helpers visible in this file.

## Integration Points
- Integrates with OMAP DRM and DSS display pipelines by connecting Kconfig/build selections to DSS device registration and OF topology discovery.
- Component-list helpers bridge device-tree graph endpoints into DRM component binding.

## Risks
- OMAP DSS registration relies on OF graph topology and list lifetime; missed unregister paths or endpoint mismatches can break component binding.
- Kconfig/build option changes can silently drop display-interface objects needed by specific boards.

## Test and Build Signals
- Build signal is successful OMAP DRM/DSS compilation under the selected Kconfig options.
- Runtime signals are clean DSS device registration/unregistration and successful component matching from OF graph endpoints.
