# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_phyp.c

## Purpose

This file is the eHEA physical-hypervisor call layer. It wraps PowerPC PAPR hypervisor calls, packs IBM bitfields into hcall registers, unpacks returned attributes, and exposes typed helper functions for adapter, queue, memory-region, port, event, and error-data operations.

## Important APIs/Data Structures

- `ehea_plpar_hcall_norets` and `ehea_plpar_hcall9` wrap `plpar_hcall_norets` and `plpar_hcall9`, retrying delayed busy responses and normalizing busy return codes.
- `get_order_of_qentries` converts requested queue entries into the encoded order expected by firmware.
- Resource allocation wrappers include `ehea_h_alloc_resource_qp`, `ehea_h_alloc_resource_cq`, `ehea_h_alloc_resource_eq`, and `ehea_h_alloc_resource_mr`.
- Resource lifecycle and registration wrappers include `ehea_h_register_rpage`, `ehea_h_register_rpage_mr`, `ehea_h_register_smr`, `ehea_h_disable_and_get_hea`, and `ehea_h_free_resource`.
- Query/modify/event wrappers include `ehea_h_query_ehea_qp`, `ehea_h_modify_ehea_qp`, `ehea_h_query_ehea`, `ehea_h_query_ehea_port`, `ehea_h_modify_ehea_port`, `ehea_h_reg_dereg_bcmc`, `ehea_h_reset_events`, and `ehea_h_error_data`.

## Control Flow

Callers provide driver structs such as `ehea_qp_init_attr`, `ehea_cq_attr`, and `ehea_eq_attr`. This file encodes those into hcall input registers, invokes the correct `H_*` operation, writes firmware handles and actual sizing values back into the structs, and maps kernel/user EPAs for QP/CQ resources when allocation succeeds. Port and adapter queries pass physical addresses of control blocks, while BCMC registration and event reset are single-call register-packing paths.

## Dependencies

The file depends on `<asm/hvcall.h>` through `ehea_phyp.h`, physical address conversion via `__pa`, eHEA bitfield macros from `ehea.h`, register-mapping helpers from `ehea_phyp.h`, and hcall/control-block definitions shared with `ehea_main.c` and `ehea_qmr.c`.

## Integration Points

`ehea_qmr.c` uses this layer for QP/CQ/EQ/MR allocation, page registration, resource free, shared MR registration, and error-data retrieval. `ehea_main.c` uses it for adapter and port queries, port modification, QP state changes, multicast/broadcast registration, event reset, and crash cleanup. `ehea_ethtool.c` indirectly reaches it through speed-setting and port-sensing helpers.

## Risks

The register packing is firmware ABI code; one wrong mask, shift, register position, or physical-address argument can allocate unusable resources or corrupt firmware state. The busy retry loop must avoid hiding permanent errors while still tolerating delayed hcall responses. Output registers are written into caller-provided structs even when callers must still check `hret`, so consumers need disciplined error handling.

## Test/Build Signals

Build signals are successful resolution of PAPR hcall symbols and all `H_*` constants. Runtime signals are successful adapter/port queries, resource allocations returning `H_SUCCESS`, page registration progressing through `H_PAGE_REGISTERED` to `H_SUCCESS`, speed/multicast changes taking effect, and error paths returning kernel errnos through higher layers.
