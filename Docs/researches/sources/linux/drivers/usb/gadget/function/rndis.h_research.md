# Research: sources/linux/drivers/usb/gadget/function/rndis.h

## Purpose
`rndis.h` defines the Remote NDIS message wire structures, implementation state, and public helper API used by RNDIS USB gadget functions. It is the contract between the RNDIS parser in `rndis.c` and function drivers that expose RNDIS over USB.

## Important APIs/data structures
The header defines packed or little-endian message structures for INIT, HALT, QUERY, SET, RESET, INDICATE_STATUS, KEEPALIVE, and packet messages. `enum rndis_state` tracks uninitialized, initialized, and data-initialized states. `rndis_resp_t` describes queued control responses. `rndis_params` holds configuration number, state, medium/speed/media state, MAC/filter/netdev pointers, vendor data, callback state, response queue, and spinlock.

## Control flow
Function drivers allocate a `rndis_params` with `rndis_register()`, set its device/vendor/medium fields, pass received control messages into `rndis_msg_parser()`, notify hosts with connect/disconnect helpers, and drain queued responses for interrupt/control delivery. Data packets are transformed through `rndis_add_hdr()` and `rndis_rm_hdr()`.

## Dependencies
The header includes Linux RNDIS constants, `u_ether.h` for `struct gether`, and `ndis.h` for optional NDIS structures. It uses `struct net_device`, `struct sk_buff`, `struct sk_buff_head`, lists, spinlocks, and fixed-endian kernel types.

## Integration points
Its primary consumers are `rndis.c` and RNDIS USB function drivers such as a CDC/RNDIS function. It bridges USB control-plane parsing with the Ethernet gadget data path and netdev carrier/filter state.

## Risks
Wire-structure layouts and endian annotations are part of the host ABI; accidental padding or field changes would break enumeration. The header exposes internals of `rndis_params`, so callers can mutate state directly unless discipline is maintained. Packet-size constants such as `RNDIS_MAX_TOTAL_SIZE` constrain response and data paths.

## Test/build signals
Compile-time signals include all RNDIS users building against the prototypes and structure definitions. Runtime validation is successful RNDIS host enumeration, response retrieval/freeing, link-state notifications, and data-plane packet wrapping/unwrapping.
