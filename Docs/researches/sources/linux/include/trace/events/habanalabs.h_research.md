# Research: sources/linux/include/trace/events/habanalabs.h

## Purpose
`habanalabs.h` defines Habana Labs accelerator tracepoints for MMU mappings, DMA allocation/mapping, communications commands, and register access.

## Important APIs/data structures
- `TRACE_SYSTEM` is `habanalabs`.
- Trace events: `habanalabs_mmu_map`, `habanalabs_mmu_unmap`, `habanalabs_dma_alloc`, `habanalabs_dma_free`, `habanalabs_dma_map_page`, `habanalabs_dma_unmap_page`, `habanalabs_comms_protocol_cmd`, `habanalabs_comms_send_cmd`, `habanalabs_comms_wait_status`, `habanalabs_comms_wait_status_done`, `habanalabs_rreg32`, `habanalabs_wreg32`, `habanalabs_elbi_read`, `habanalabs_elbi_write`
- Event classes/templates: `habanalabs_mmu_template`, `habanalabs_dma_alloc_template`, `habanalabs_dma_map_template`, `habanalabs_comms_template`, `habanalabs_reg_access_template`
- Event classes cover MMU map/unmap, DMA alloc/free, DMA page map/unmap, communication protocol/status events, and 32-bit register read/write/ELBI access with device names and addresses.

## Control flow
The driver emits traces around memory translation updates, DMA lifecycle operations, firmware/communication command waits, and register IO.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads rely on Habana device pointers, DMA addresses, virtual/physical addresses, and register offsets.

## Integration points
Integrated with the Habanalabs accelerator driver for debugging device memory management, firmware communication, and MMIO paths.

## Risks
Register and address traces may expose sensitive hardware state; missing caller strings or device names reduce usefulness on multi-device systems.

## Test/build signals
Build verifies class prototypes against driver call sites; runtime validation is enabling `events/habanalabs/*` while exercising DMA, MMU, and command paths.
