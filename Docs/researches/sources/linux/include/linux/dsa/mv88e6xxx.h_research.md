# Research: sources/linux/include/linux/dsa/mv88e6xxx.h

## Purpose
This header defines VLAN identifiers reserved by the Marvell mv88e6xxx DSA tagger.

## Important APIs/data structures
- `MV88E6XXX_VID_STANDALONE` marks standalone traffic.
- `MV88E6XXX_VID_BRIDGED` uses the last VLAN ID as the bridged marker.

## Control flow
Tagger and switch code use these constants when classifying or encoding standalone versus bridged forwarding contexts. The header has no functions.

## Dependencies
It depends on `VLAN_N_VID` from VLAN definitions in including contexts.

## Integration points
It integrates Marvell DSA tagger metadata with VLAN-based classification used by mv88e6xxx switch drivers.

## Risks
The reserved VID values must not collide with user VLAN semantics in the relevant tagging mode. Changing them affects packet classification and compatibility with existing driver logic.

## Test/build signals
Build coverage comes from mv88e6xxx DSA code. Runtime signals include correct forwarding distinction between standalone and bridged ports.
