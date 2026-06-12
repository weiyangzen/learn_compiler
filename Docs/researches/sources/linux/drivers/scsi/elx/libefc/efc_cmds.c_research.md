# Research: sources/linux/drivers/scsi/elx/libefc/efc_cmds.c

## Purpose
Implements libefc's hardware command wrapper layer. It translates domain, nport, and remote-node lifecycle operations into SLI-4 mailbox commands and resource allocations, then converts mailbox completions back into libefc state-machine events.

## Important APIs/Data Structures
- Nport APIs: `efc_cmd_nport_alloc`, `efc_cmd_nport_attach`, `efc_cmd_nport_free`.
- Domain APIs: `efc_cmd_domain_alloc`, `efc_cmd_domain_attach`, `efc_cmd_domain_free`.
- Node APIs: `efc_cmd_node_alloc`, `efc_cmd_node_attach`, `efc_cmd_node_detach`, `efc_node_free_resources`.
- Uses `struct efc_dma` for service-parameter buffers, `struct efc_remote_node` for RPI state, and `struct libefc_function_template::issue_mbox_rqst` to submit mailbox commands.

## Control Flow
Nport allocation reserves a VPI, optionally reads default WWPN/WWNN with `READ_SPARM64`, initializes the VPI, and posts `EFC_EVT_NPORT_ALLOC_OK` or failure through `efc_nport_cb`. Nport attach issues `REG_VPI`, marks `attaching`, and posts attach completion from the callback. Free issues `UNREG_VPI` if attached, defers free if attach is in progress, or posts free immediately.

Domain allocation allocates DMA, reserves a VFI, initializes it with the current FCFI, reads service parameters, notifies the physical nport allocation, and posts hardware-domain allocation events. Domain attach issues `REG_VFI`, and domain free issues `UNREG_VFI`. Remote-node allocation reserves an RPI, attach issues `REG_RPI`, and detach issues `UNREG_RPI`; callbacks post node attach/free events.

## Dependencies
Depends on SLI-4 command builders and resource managers (`sli_cmd_*`, `sli_resource_alloc/free`, `SLI4_RSRC_*`, `SLI4_BMBX_SIZE`) from `../libefc_sli/sli4.h`. It depends on `efc_sm.h` and callback entry points implemented in `efc_domain.c`, `efc_nport.c`, and `efc_node.c`.

## Integration Points
This file is the hardware-facing side of the state machines. `efc_domain.c` calls domain commands during discovered-domain lifecycle. `efc_nport.c` calls nport commands during physical and NPIV port attach/free. `efc_node.c` and device/fabric states call node attach/detach to register or unregister remote ports.

## Risks
The code is asynchronous and lifetime-sensitive: callbacks may arrive after a free request, so `free_req_pending` and attached/attaching flags must stay coherent. Error paths must release DMA and SLI resources exactly once. The source snapshot contains apparent duplicated fragments near `efc_cmd_node_alloc` and an extra brace around the nport attach callback area; those are strong build-failure signals if present in the active tree.

## Test/Build Signals
Build should catch syntax issues and mismatched callback prototypes. Runtime validation should exercise success and failure of `INIT_VPI`, `REG_VPI`, `INIT_VFI`, `REG_VFI`, `REG_RPI`, and unregister flows, including attach-in-progress free, mailbox status failures, and resource allocation failure paths.
