# Research: sources/linux/drivers/net/ethernet/google/gve/gve_adminq.h

## Purpose
`gve_adminq.h` defines the gVNIC admin queue ABI shared between the driver and device. It enumerates command opcodes/statuses, describes device-option records, defines packed command payload structures with compile-time size assertions, documents queue/page-list/stat/PTYPE/flow/RSS/timestamp command formats, and declares admin queue helper functions.

## Important APIs/Data Structures
- `enum gve_adminq_opcodes` lists standard admin commands such as describe, configure resources, page-list registration, queue create/destroy, stats, link speed, PTYPE map, compatibility verification, flow query, timestamp, RSS query, and the extended-command wrapper.
- `enum gve_adminq_extended_cmd_opcodes` currently defines `GVE_ADMINQ_CONFIGURE_FLOW_RULE`.
- `enum gve_adminq_statuses` maps device completion statuses to semantic errors handled in `gve_adminq.c`.
- Device discovery structures include `gve_adminq_describe_device`, `gve_device_descriptor`, `gve_device_option`, and option-specific payloads for GQI/DQO, jumbo frames, buffer sizes, ring modification, flow steering, RSS, and NIC timestamp.
- Capability definitions include driver capability flags and supported-feature masks.
- Resource and queue structures include `gve_adminq_configure_device_resources`, page-list registration commands, Tx/Rx queue create/destroy commands, and `gve_queue_resources`.
- Reporting and lookup structures include stats reports, link speed, NIC timestamp, PTYPE map, flow-rule query/configuration, and RSS config/query records.
- `union gve_adminq_command` is the fixed 64-byte ring entry used by the admin queue.
- Function prototypes expose allocation, release, describe, resource configuration, queue creation/destruction, page-list registration, reporting, flow, RSS, timestamp, and PTYPE-map commands.

## Control Flow
The header does not execute logic, but it encodes command flow constraints. Normal admin commands must fit in the 64-byte `union gve_adminq_command`; larger commands are wrapped in `GVE_ADMINQ_EXTENDED_COMMAND` with a DMA address for the inner payload. Device describe returns a descriptor followed by a sequence of variable-length options. Queue create commands choose raw-addressing by using `GVE_RAW_ADDRESSING_QPL_ID` or reference a registered QPL id.

## Dependencies
- Kernel `static_assert` support from `<linux/build_bug.h>`.
- Types from `gve.h` are referenced through included compilation context for flow specs and private prototypes.
- EtHTool RSS parameter types are used by declared RSS functions.
- All multi-byte device fields are big-endian and must be converted by implementation code.

## Integration Points
- `gve_adminq.c` is the primary implementation of every function prototype here.
- `gve.h` embeds admin queue pointers/counters and uses admin-defined flow/PTYPE structures.
- Data-path setup files rely on queue command structures and `gve_queue_resources` layout.
- EtHTool and flow-rule code interact with RSS and flow admin commands declared here.

## Risks
- This is a device ABI header; structure size or field-order changes can break compatibility. The `static_assert()` checks are critical.
- The comment says normal commands are restricted to 56 bytes of payload, while the union ring entry is 64 bytes including opcode/status; implementations must preserve that distinction.
- New device options need both ABI definitions here and parser support in `gve_adminq.c`.
- Endian annotations must be respected by all callers.
- Extended-command DMA memory lifetime must cover device execution only; the implementation frees it after synchronous completion.

## Test/Build Signals
- Compile-time `static_assert()` failures are the strongest ABI layout signal.
- Admin queue probe tests should validate describe-device, option parsing, and queue/resource commands.
- Sparse/endian checking should be used to catch missing `cpu_to_be*()` and `be*_to_cpu()` conversions.
- Flow steering and RSS tests should exercise normal and extended command payloads.
