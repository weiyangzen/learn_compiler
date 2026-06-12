# Research: sources/linux/include/uapi/linux/atm.h

## Purpose
`atm.h` defines the general Asynchronous Transfer Mode socket ABI: cell constants, AAL protocol numbers, ATM socket-option encoding, traffic/QoS structures, PVC and SVC socket addresses, and helper predicates.

## Important APIs/Data Structures
Key constants include ATM cell sizes, AAL protocol values, socket options `SO_SETCLP`, `SO_CIRANGE`, `SO_ATMQOS`, `SO_ATMSAP`, `SO_ATMPVC`, and `SO_MULTIPOINT`, cell-header masks, PTI codes, and traffic classes. `struct atm_trafprm` describes traffic shaping and ABR parameters, `struct atm_qos` combines TX/RX traffic parameters and AAL, `struct sockaddr_atmpvc` identifies PVCs, `struct sockaddr_atmsvc` identifies SVCs, and `struct atmif_sioc` carries interface ioctl data.

## Control Flow
Userspace creates ATM sockets with an AAL protocol, sets QoS/SAP/PVC socket options, binds or connects to PVC/SVC addresses, and uses ATM-specific ioctls through `atmif_sioc` for interface operations.

## Dependencies
The header includes `linux/compiler.h`, `linux/atmapi.h`, `linux/atmsap.h`, `linux/atmioc.h`, and `linux/types.h`.

## Integration Points
It is the core include for ATM protocol stacks, atmsigd, CLIP, LANE, MPOA, PPPoATM, and ATM driver utilities.

## Risks
The socket-option encoding reserves limited bits for level/number/size and is called out as imperfect. ABI alignment via `__ATM_API_ALIGN` and fixed address lengths must be preserved. QoS fields can be partially specified, so policy code must handle defaults.

## Test/Build Signals
Signals include ATM userspace compilation through `<atm.h>`, socket option round trips, PVC/SVC bind/connect tests, QoS validation, and 32-bit/64-bit alignment checks.
