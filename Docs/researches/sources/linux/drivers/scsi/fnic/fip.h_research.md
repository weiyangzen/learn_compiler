# Research: sources/linux/drivers/scsi/fnic/fip.h

## Purpose

`fip.h` declares fnic-specific Fibre Channel over Ethernet Initialization Protocol support. It defines FIP states, VLAN tracking, packed FIP frame layouts, FIP timing constants, public FIP handler prototypes, and optional debug dumping for FIP Ethernet frames.

## Important APIs/Data Structures

- `FCOE_ALL_FCFS_MAC` and `FCOE_MAX_SIZE` define common FIP/FCoE addressing and advertised size constants.
- `FCOE_CTLR_FIPVLAN_TOV`, `FCOE_CTLR_FCS_TOV`, and `FCOE_CTLR_MAX_SOL` define discovery timing and retry limits.
- Descriptor-list length constants define expected FIP payload sizes for VLAN request, discovery solicitation, keep alive, VN keep alive, and FLOGI.
- `enum fdls_vlan_state` tracks whether a VLAN is available or has already had discovery sent.
- `enum fdls_fip_state` tracks FIP progress from init through VLAN discovery, FCF discovery, FLOGI started, and FLOGI complete.
- `struct fcoe_vlan` stores discovered VLAN IDs and solicitation state on `fnic->vlan_list`.
- Packed frame structures describe VLAN request/notification, VN port keep alive, ENode keep alive, CVL, FIP FLOGI request/response, discovery solicitation, and discovery advertisement payloads.
- Public prototypes expose VLAN response processing, discovery response processing, FLOGI response processing, timer work, keep-alive work, send/start functions, CVL processing, and VLAN timeout handling.
- `fnic_debug_dump_fip_frame()` prints FIP operation/subcode and dumps bytes when `FNIC_DEBUG` is enabled.

## Control Flow

The header does not implement the FIP state machine, but its enum values define the states used by `fip.c`. The expected flow is VLAN discovery, FCF discovery, FIP FLOGI, then FDLS FC discovery after successful FIP login. Timer callbacks and keep-alive handlers declared here drive retries and link recovery.

## Dependencies

- Includes `fdls_fc.h` for embedded FC FLOGI structures and FC/FCoE constants.
- Includes `fnic_fdls.h` for fnic discovery state structures referenced through `struct fnic`.
- Includes `<scsi/fc/fc_fip.h>` for standard FIP descriptor and header definitions.
- Exposes `fnic_fip_queue` workqueue integration.

## Integration Points

`fip.c` implements the declared functions. `fnic.h` stores the required timers, VLAN list, work structures, and FIP frame queue. FDLS discovery begins after FIP FLOGI succeeds and `fnic_fdls_disc_start()` is called. FIP cleanup and CVL processing interact with FDLS link-down handling and firmware reset paths.

## Risks

- Packed FIP layouts must match descriptor lengths exactly; mismatches can break interoperability with FCFs.
- VLAN and FIP state enums are simple integer states without type-safe transition enforcement.
- The debug helper assumes a FIP header immediately follows the Ethernet header.
- Timing constants are protocol-sensitive and shared with timer code in `fip.c`.

## Test/Build Signals

- Build coverage should include `fip.c`, `fnic.h`, and FDLS code that includes this header.
- Runtime signals include successful VLAN discovery, FCF selection, FIP FLOGI, keep-alive exchange, CVL recovery, and transition into FDLS target discovery.
- Debug builds can use FIP frame dumps to verify operation/subcode handling.
