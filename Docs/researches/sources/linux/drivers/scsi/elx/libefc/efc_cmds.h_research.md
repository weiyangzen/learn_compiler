# Research: sources/linux/drivers/scsi/elx/libefc/efc_cmds.h

## Purpose
Declares the hardware command wrapper interface exported by `efc_cmds.c` to the domain, nport, and node state-machine implementations.

## Important APIs/Data Structures
- `EFC_SPARAM_DMA_SZ` defines the 112-byte service-parameter DMA buffer size used by domain and nport mailbox commands.
- Declares nport operations: allocation, attach, and free.
- Declares domain operations: allocation, attach, and free.
- Declares remote-node operations: allocation, attach, detach, and resource free.

## Control Flow
Consumers call these functions when entering lifecycle states. The functions usually initiate asynchronous mailbox work and later report completion through `efc_domain_cb`, `efc_nport_cb`, or `efc_remote_node_cb`; callers therefore transition into wait states after successful submission.

## Dependencies
Uses forward-declared libefc structures from `efclib.h`/`efc.h`: `struct efc`, `struct efc_nport`, `struct efc_domain`, `struct efc_remote_node`, and `struct efc_dma`. It intentionally hides SLI mailbox details from higher-level state-machine code.

## Integration Points
`efc_domain.c` uses `efc_cmd_domain_alloc`, `efc_cmd_domain_attach`, and `efc_cmd_domain_free`. `efc_nport.c` uses the nport command functions. `efc_node.c`, `efc_device.c`, and `efc_fabric.c` use node attach/detach/resource calls through the node helper functions.

## Risks
The functions return submission status, not final hardware completion, so caller state machines must not treat zero return as completed work. `EFC_SPARAM_DMA_SZ` must remain compatible with the SLI `READ_SPARM64` payload offsets used in `efc_cmds.c`.

## Test/Build Signals
Compile coverage should verify all prototypes match their definitions and callers. Runtime signals come from mailbox callback events: expected transitions from allocation wait states to attach wait states, and failure transitions on nonzero mailbox status.
