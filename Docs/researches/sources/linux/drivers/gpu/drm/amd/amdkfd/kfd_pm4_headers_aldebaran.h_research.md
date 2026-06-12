# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_aldebaran.h

## Purpose
This header defines the Aldebaran-specific MAP_PROCESS packet variant used for per-debug-VMID and richer debugger control. It extends the AI process-mapping layout with debug flags and watchpoint registers required by Aldebaran-class devices.

## Important APIs/Data Structures
- `struct pm4_mes_map_process_aldebaran` is the only packet layout in this file.
- `bitfields2` includes PASID, `single_memops`, cleaner shader enable, debug VMID, `new_debug`, TMZ, DIQ enable, and process quantum.
- The packet carries page-table base low/high, shared-memory base/config, shader TBA/TMA, GDS context address, GWS/OAC/GDS/queue counts, `spi_gdbg_per_vmid_cntl`, four `tcp_watch_cntl[]` entries, and completion signal words.

## Control Flow
The header has no executable flow. `pm_map_process_aldebaran()` in `kfd_packet_manager_v9.c` casts a packet buffer to this structure and fills fields from `qcm_process_device`, `kfd_process_device`, process debug flags, and device watchpoint count. The structure size is exported through `kfd_aldebaran_pm_funcs.map_process_size`.

## Dependencies
This header assumes `union PM4_MES_TYPE_3_HEADER` is already defined, typically by including `kfd_pm4_headers_ai.h` first. It uses fixed-width integer types from the includer. It is paired with `IT_MAP_PROCESS` from `kfd_pm4_opcodes.h` and with packet-manager code that selects the Aldebaran vtable for GC 9.4.2/9.4.3/9.4.4/9.5.0-class devices.

## Integration Points
The packet is used only by the Aldebaran packet-manager function table. Process/debug integration comes from `kfd_process` fields such as `debug_trap_enabled`, `dbg_flags`, `spi_dbg_override`, `spi_dbg_launch_mode`, and `watch_points`. HWS consumes the resulting packet during runlist mapping to configure process VM, debug, trap, and watchpoint state.

## Risks
The header does not define its own PM4 header union, so include order is mandatory. `tcp_watch_cntl[4]` must remain consistent with `num_of_watch_points` handling in the builder. Debug-related fields are security-sensitive because they program per-process debug behavior during queue scheduling. Any mismatch between GC selection and this layout can cause malformed MAP_PROCESS packets.

## Test/Build Signals
Build validation is compilation of `kfd_packet_manager_v9.c` with both AI and Aldebaran headers included. Runtime validation should include queue mapping on Aldebaran-family hardware, debugger attach/detach, watchpoint programming, single-memory-operation debug mode, and enforced isolation cleaner-shader behavior. CRIU and process restore should also verify that debug state is remapped correctly after queue recreation.
