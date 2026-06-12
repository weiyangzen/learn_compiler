# Research: sources/linux/include/sound/sof/topology.h

## Purpose
Describes SOF IPC3 topology objects for components, buffers, pipelines, component connections, process modules, and event metadata.

## Important APIs/Data Structures
- Structures: `sof_ipc_comp`, `sof_ipc_cmd_hdr`, `sof_ipc_buffer`, `sof_ipc_comp_config`, `sof_ipc_comp_host`, `sof_ipc_comp_dai`, `sof_ipc_comp_mixer`, `sof_ipc_comp_volume`, `sof_ipc_comp_src`, `sof_ipc_comp_asrc`, `sof_ipc_comp_mux`, `sof_ipc_comp_tone`, and 8 more.
- Enums: `sof_comp_type`, `sof_volume_ramp`, `sof_ipc_process_type`, `sof_ipc_pipe_sched_time_domain`, `sof_event_types`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_TOPOLOGY_H__`, `SOF_XRUN_STOP`, `SOF_XRUN_UNDER_ZERO`, `SOF_XRUN_OVER_NULL`, `SOF_MEM_CAPS_RAM`, `SOF_MEM_CAPS_ROM`, `SOF_MEM_CAPS_EXT`, `SOF_MEM_CAPS_LP`, `SOF_MEM_CAPS_HP`, `SOF_MEM_CAPS_DMA`, `SOF_MEM_CAPS_CACHE`, `SOF_MEM_CAPS_EXEC`, `SOF_MEM_CAPS_L3`, `SOF_BUF_OVERRUN_PERMITTED`, and 2 more.

## Control Flow
Topology loaders translate ALSA topology tuples into these IPC structures, create buffers/components/pipelines, connect components, then mark pipelines ready. Free messages unwind the graph. Component-specific structs embed `sof_ipc_comp` plus format/config fields interpreted by firmware.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Consumes `sof/header.h` and is paired with DAI, stream, and control headers. It is the ABI boundary between topology files, SOF host parsing, and firmware graph creation.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
