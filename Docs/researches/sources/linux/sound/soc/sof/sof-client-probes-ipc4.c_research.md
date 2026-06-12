# Research: sources/linux/sound/soc/sof/sof-client-probes-ipc4.c

## Purpose
Implements IPC4-specific probe operations for the generic SOF probes client.

## Important APIs/Data Structures
Exports `ipc4_probe_ops`. Defines IPC4 DMA/node IDs, probe runtime parameter IDs, probe gateway config, probe point/info formats, probe type/index macros, and uses cached `struct sof_man4_module` for the probe module.

## Control Flow
The module lookup finds the probe module by hard-coded UUID and caches manifest data. Init sends `MOD_INIT_INSTANCE` with gateway node and DMA buffer size. Deinit sends `MOD_DELETE_INSTANCE`. Points-info issues IPC4 set/get-data with active or available parameter IDs, then converts IPC4 probe points into generic descriptors. Add/remove convert generic descriptors or IDs into IPC4 payload arrays and send set-data messages.

## Dependencies
Depends on IPC4 headers, SOF client IPC4 module/widget lookup helpers, IPC4 large config set/get transport, and generic probes interfaces.

## Integration Points
Selected by the generic probes client for IPC4 firmware. Human-readable point printing resolves module/instance IDs back to SOF widgets for debug output.

## Risks
Probe UUID is hard coded; firmware manifest changes can break probing. Buffer IDs encode module, instance, type, and index fields, so incorrect bit handling misroutes probes. Available probe listing can allocate max-payload buffers and should be tested with large manifests.

## Test/Build Signals
Validation includes module UUID lookup, init/deinit lifecycle, active and available point listing, add/remove round trips, point-print output with widget names, and IPC4 payload boundary tests.
