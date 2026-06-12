# Research: sources/linux/include/linux/pds/pds_adminq.h

## Purpose
Defines the AMD/Pensando PDS Core AdminQ and NotifyQ wire contracts used by kernel clients to register with the core device, configure logical interfaces and queues, manage vDPA and live migration features, and issue firmware-control RPC/query operations. The file is a packed protocol header rather than an implementation unit.

## Important APIs/Data Structures
Key exports are `enum pds_core_adminq_opcode`, `enum pds_core_notifyq_opcode`, the 64-byte `union pds_core_adminq_cmd`, the 16-byte `union pds_core_adminq_comp`, and the 64-byte `union pds_core_notifyq_comp`. LIF structures include `pds_core_lif_identity`, `pds_core_lif_info`, and LIF get/set/init/reset commands. Queue setup uses `pds_core_q_identity`, `pds_core_q_identify_cmd`, and `pds_core_q_init_cmd`. Client proxying uses `pds_core_client_reg_cmd`, `pds_core_client_request_cmd`, and matching completions. vDPA, live migration, dirty tracking, and fwctl sections define command payloads that are overlaid in the common AdminQ command union. `pdsc_color_match()` interprets the completion ring color bit, and `pdsc_adminq_post()` is the external posting API.

## Control Flow
Callers construct one command overlay, post it through `pdsc_adminq_post()`, and receive one completion overlay. Identify/init flows pass DMA addresses for firmware-written data, while short operations return state directly in completion fields. NotifyQ consumers inspect `ecode` and reinterpret the 64-byte event as link, reset, client, or generic data. Completion ownership is tracked by `PDS_COMP_COLOR_MASK`, whose meaning alternates on descriptor-ring wrap.

## Dependencies
The header depends on kernel integer/endian types, bit helpers such as `BIT`, `GENMASK`, `FIELD_GET`, and status codes from `pds_core_if.h`. It references `struct pdsc` opaquely and assumes DMA-coherent buffers provided by callers.

## Integration Points
PDS core, auxiliary-client, vDPA, VFIO live migration, and fwctl drivers share this ABI with device firmware. `union pds_core_adminq_cmd` is the central integration point because every subfeature must fit the fixed AdminQ descriptor layout.

## Risks
ABI drift is the main risk: descriptor sizes, packed layout, little-endian fields, and fixed opcode values must match firmware. `PDS_CORE_ADDR_MASK`-style address constraints and DMA length fields require caller validation. Dirty tracking commands have region-count and non-overlap constraints that are documented here but enforced elsewhere. Firmware-control RPCs may use inline or indirect buffers, so flag/size/SG element mismatches can corrupt requests.

## Test/Build Signals
Compile-time `static_assert()` checks verify the AdminQ, completion, and NotifyQ union sizes. Meaningful testing requires PDS firmware or driver-level tests that issue AdminQ commands, exercise descriptor wrap color changes, and validate DMA result buffers.
