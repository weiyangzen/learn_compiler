# Research: sources/linux/net/can/j1939/address-claim.c

## Purpose
`address-claim.c` implements J1939 address-claim handling. It maintains NAME-to-source-address resolution from address-claim traffic and fixes outgoing packets that specify names instead of resolved addresses.

## Important APIs/data structures
- `j1939_ac_fixup()` validates outgoing address-claim messages, unmaps stale ECU state, and resolves source/destination names to addresses for transmission.
- `j1939_ac_recv()` processes received packets to populate source/destination names and dispatch address-claim messages.
- `j1939_ac_process()` updates the ECU cache for address claims, resolves contention by NAME ordering, handles idle address claims, and starts the 250 ms claim timer.
- `j1939_skb_to_name()` reads the 64-bit J1939 NAME from an address-claim payload.

## Control flow
Outgoing flow enters `j1939_ac_fixup()` from `j1939_send_one()`. Address-claimed PGNs are strictly validated as 8-byte broadcast claims with matching source name and source address; non-claim packets resolve names through the bus cache before the CAN frame is built.

Receive flow enters `j1939_ac_recv()` from `j1939_can_recv()`. Address-claimed PGNs are processed under the J1939 private lock: an ECU is found or created, pending timers are canceled, address contention is resolved, previous mappings are removed, and a timer is started before committing the mapping. Other packets use current address mappings to annotate names in the skb control block.

## Dependencies
This file depends on `j1939-priv.h` for `struct j1939_priv`, `struct j1939_ecu`, skb control-block access, PGN/address helpers, ECU lookup/mapping, and timers. It also uses netdevice logging and skb payload access.

## Integration points
It sits between `main.c` CAN frame conversion and both socket/transport delivery. `bus.c` owns ECU storage and delayed mapping. `socket.c` and transport logic benefit from resolved names and local ECU flags stored in the skb control block.

## Risks
Address-claim correctness depends on seeing local echo in bus order, as noted by the file comments. NAME comparison determines contention winners, so malformed or zero names are rejected. Delayed 250 ms mapping means callers must tolerate temporarily unresolved names. Incorrect handling of address-claim requests could block legitimate request replies.

## Test/build signals
Runtime signals include address-claim packets creating ECU entries only after the timer, conflicting claims choosing the lower NAME, idle claims unmapping ECUs, outgoing claims failing on bad DLC/destination/name mismatch, and name-based sends resolving to source/destination addresses.
