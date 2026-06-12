# Research: sources/linux/include/uapi/linux/atmarp.h

## Purpose
`atmarp.h` defines Classical IP over ATM ARP daemon ioctls and control message structures.

## Important APIs/Data Structures
Constants define retry delay and unresolved packet queue limits. Ioctls include `ATMARPD_CTRL`, `ATMARP_MKIP`, `ATMARP_SETENTRY`, and `ATMARP_ENCAP`. `enum atmarp_ctrl_type` distinguishes need, update, and wait events. `struct atmarp_ctrl` carries type, IP address, ATM address, QoS, and service access point data.

## Control Flow
The ARP daemon takes control of a socket, receives resolution requests, updates or hides entries, attaches sockets to IP, and changes encapsulation for Classical IP over ATM.

## Dependencies
The header includes `linux/types.h`, `linux/atmapi.h`, and `linux/atmioc.h`, and relies on ATM address/QoS definitions through included ATM headers in consuming code.

## Integration Points
It integrates `atmarpd`, CLIP interfaces, and the ATM stack's ARP resolution path.

## Risks
Incorrect ARP entries can blackhole traffic or map IP traffic to the wrong ATM VC. The control daemon is part of the data-plane setup, so daemon failure affects connectivity.

## Test/Build Signals
Signals include daemon build coverage, ioctl tests for control/MKIP/set-entry/encapsulation, and CLIP connectivity tests with unresolved and resolved peers.
