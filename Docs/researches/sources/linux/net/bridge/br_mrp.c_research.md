# Research: sources/linux/net/bridge/br_mrp.c

## Purpose
`br_mrp.c` implements bridge Media Redundancy Protocol (MRP) core behavior. It creates and deletes MRP instances, assigns ring and interconnect ports, controls MRP state/roles, generates software MRP test frames when hardware cannot offload them, processes received MRP frames, and forwards protocol frames according to ring/interconnect role rules.

## Important APIs and Data Structures
- Instance lifecycle: `br_mrp_add()`, `br_mrp_del()`, `br_mrp_port_del()`, and `br_mrp_enabled()`.
- Role/state control: `br_mrp_set_port_state()`, `br_mrp_set_port_role()`, `br_mrp_set_ring_state()`, `br_mrp_set_ring_role()`, `br_mrp_set_in_state()`, and `br_mrp_set_in_role()`.
- Test control: `br_mrp_start_test()` and `br_mrp_start_in_test()`.
- Internal frame handling uses `struct br_frame_type mrp_frame_type`, `br_mrp_process()`, and `br_mrp_rcv()`.
- The central state object is `struct br_mrp`, containing ring ID, interconnect ID, priority, port RCU pointers, state/role fields, transition counters, delayed works, miss counters, and offload flags.

## Control Flow
- `br_mrp_add()` validates unique ring ID and unique port ifindices, allocates `struct br_mrp`, marks primary and secondary ports forwarding and MRP-aware, registers the MRP frame handler on first instance, initializes delayed work, links the instance, and asks switchdev to add it.
- `br_mrp_del_impl()` cancels software test work, disables switchdev test generation and roles, resets all MRP ports to normal bridge state, clears `BR_MRP_AWARE`, removes the instance, and unregisters the frame handler when the list becomes empty.
- `br_mrp_start_test()` and `br_mrp_start_in_test()` first request switchdev test generation; if hardware returns software-backup support, delayed work emits MRP_Test or MRP_InTest skbs and monitors missed frames.
- Received `ETH_P_MRP` frames enter through the registered frame type. `br_mrp_rcv()` identifies ring versus interconnect TLVs and forwards to primary, secondary, and interconnect ports based on MRM/MRC/MRA/MIM/MIC behavior.
- MRM/MRA/MIM processing resets miss counters on expected test frames and notifies userspace when ring or interconnect connectivity changes.

## Dependencies
- Depends on `br_private_mrp.h` protocol structures, switchdev MRP helpers from `br_mrp_switchdev.c`, `br_forward()` for protocol frame forwarding, bridge frame handler registration from `br_input.c`, netdevice transmit, delayed work, RCU port pointers, and bridge STP state constants.
- Uses `br_mrp_ring_port_open()` and `br_mrp_in_port_open()` from the MRP netlink file to update port flags and notify link state.

## Integration Points
- `br_mrp_netlink.c` parses rtnetlink attributes and calls the public MRP APIs here.
- `br_if.c` calls `br_mrp_port_del()` during port deletion.
- `br_input.c` dispatches MRP Ethernet frames through `br_add_frame()` registration.
- `br_forward.c` forwards cloned/original MRP frames to other MRP ports.
- `br_mrp_switchdev.c` decides whether hardware fully handles roles/tests or software fallback is required.

## Risks
- MRP is incompatible with enabled STP at parse time; bypassing that check can create conflicting topology control.
- Port uniqueness across primary, secondary, and interconnect roles is enforced manually across all MRP instances.
- Software test work uses timers, miss counters, and RCU port dereferences; deletion must cancel work before clearing ports.
- Frame forwarding rules for MRA/MIM/MIC are role- and TLV-specific; simplifying them can introduce loops or suppress required control frames.
- Some switchdev failures occur after software state has been partially updated and require full rollback through `br_mrp_del_impl()`.

## Test and Build Signals
- Test instance add/delete, duplicate ring ID rejection, duplicate port rejection, port removal cleanup, ring/interconnect role changes, port blocking/forwarding state, and software fallback test generation.
- Validate received ring and interconnect frames for MRM, MRC, MRA, MIM, and MIC roles, including open/closed notifications.
- Build with and without `CONFIG_NET_SWITCHDEV` to cover hardware, software backup, and unsupported paths.
