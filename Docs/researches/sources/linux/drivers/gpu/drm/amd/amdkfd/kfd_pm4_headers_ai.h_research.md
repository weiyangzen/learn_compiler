# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_ai.h

## Purpose
This header defines AI/GFX9-era MES and MEC PM4 packet layouts used by `kfd_packet_manager_v9.c`. It covers set-resources, runlist, map-process, map-process-VM, map/unmap queues, query status, release-mem, and write-data MMIO packets.

## Important APIs/Data Structures
- `union PM4_MES_TYPE_3_HEADER` is the shared packet header with `u32All`.
- `struct pm4_mes_set_resources` adds XNACK retry-disable checking and wider GDS heap fields relative to VI.
- `struct pm4_mes_runlist` includes `chained_runlist_idle_disable`.
- `struct pm4_mes_map_process` carries page-table base as full low/high words, shader trap TBA/TMA, cleaner shader enable, debug VMID fields, SDMA enable, high GDS size bits, and queue counts.
- `struct pm4_mes_map_queues` adds `extended_engine_sel` and `gws_control_queue`.
- `struct pm4_mes_unmap_queues` adds extended SDMA engine select and wider doorbell offsets.
- `struct pm4_mec_write_data_mmio` supports dequeue wait-count register programming.

## Control Flow
The header has no runtime control flow. Packet-manager code chooses structures by packet type, zeroes the target buffer, fills the header using `pm_build_pm4_header()`, and writes bitfields defined here. The layout names and packet sizes become the sizes exported in `kfd_v9_pm_funcs`.

## Dependencies
The header depends on includers for fixed-width integer definitions. It shares guard names with the VI PM4 header for common concepts, so it is intended to be included in source files that need the AI packet ABI, not mixed arbitrarily with VI definitions. Builders pair these layouts with opcodes from `kfd_pm4_opcodes.h`.

## Integration Points
`kfd_packet_manager_v9.c` directly includes this header and uses most of its packet structures. DQM and packet-manager generic code indirectly depend on the `sizeof()` values exported from these structures when sizing HIQ packets and runlist IBs. Dequeue wait-count tuning depends on `pm4_mec_write_data_mmio`.

## Risks
This is a hardware/FW ABI header; any field width, order, or structure size change can break packet submission. Several enum values are reused from VI naming with `_vi` suffixes even in the AI header, which can mislead maintainers. Extended engine selection must stay aligned with packet-manager logic for SDMA engine IDs. The duplicated low-latency enum line in the source text is syntactically suspicious and should be watched by build coverage. Include guard collisions can hide definitions if the wrong PM4 header was included first.

## Test/Build Signals
The strongest build signal is successful compilation of `kfd_packet_manager_v9.c` and structure references for all exported packet sizes. Runtime signals include accepted GFX9+ MAP_PROCESS, RUN_LIST, MAP_QUEUES, UNMAP_QUEUES, QUERY_STATUS, and WRITE_DATA packets. Tests should cover GWS queues, extended SDMA engines, XNACK-chain set-resources, debug trap fields, and dequeue wait-count commands.
