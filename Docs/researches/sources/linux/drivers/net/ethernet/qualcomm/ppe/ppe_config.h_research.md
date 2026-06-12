# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe_config.h

## Purpose
This header publishes PPE configuration constants, data structures, enums, and helper prototypes used to configure queueing, scheduling, service codes, counters, RSS hashing, and queue-to-ring mapping.

## Important APIs/Data Structures
- Queue constants define destination/CPU/service-code base ranges, priority/hash counts, EDMA bypass service code, RSS mode bits, and queue bitmap word count.
- `struct ppe_scheduler_cfg`, `enum ppe_resource_type`, and `struct ppe_queue_ucast_dest` describe scheduler and queue mapping inputs.
- `struct ppe_sc_bypass` and `struct ppe_sc_cfg` model service-code bypass/action fields across ingress, egress, counters, and tunnel processing.
- `struct ppe_rss_hash_cfg` models RSS masks, seed, mix values, and finalization values.
- Public prototypes expose the setters implemented in `ppe_config.c`, including `ppe_hw_config()`.

## Control Flow
The header has no runtime control flow. It defines the typed contract for callers that want to configure PPE tables through `ppe_config.c`.

## Dependencies
It includes Linux types and `ppe.h`, and relies on bitmap declaration macros for service-code bypass arrays.

## Integration Points
`ppe_config.c` implements these interfaces. `ppe.c` calls `ppe_hw_config()`. Other PPE-related drivers can include this header to map EDMA rings, assign queue resources, set service codes, and enable counters without knowing raw register offsets.

## Risks
Enums and bitmap sizes must match hardware tables and `ppe_regs.h` fields. Some structures contain plain `int` fields without range-enforced types, so validation is mainly in helper implementations or left to callers. Changes to service-code enum ordering alter hardware bitmap meaning.

## Test/Build Signals
Compile-time signal is agreement between callers and `ppe_config.c`. Runtime signal is successful programming through the exported helpers and expected PPE queue/service/RSS behavior.
