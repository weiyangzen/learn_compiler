# Research: sources/linux/include/linux/openvswitch.h

## Purpose
Provides kernel-only Open vSwitch compatibility constants not exposed through the main UAPI header.

## Important APIs/data structures
Defines `OVS_CLONE_ATTR_EXEC`, an attribute flag/value used with OVS clone action execution semantics.

## Control flow
OVS action parsing or execution code reads the clone attribute and uses the value to decide whether cloned actions should be executed.

## Dependencies
Depends on Open vSwitch datapath action parsing code and the broader OVS netlink ABI definitions elsewhere.

## Integration points
Integrates kernel datapath internals with OVS action attributes while keeping this helper outside the UAPI header.

## Risks
Attribute numbering must stay consistent with the datapath parser. Misinterpreting the exec flag can change packet action behavior.

## Test/build signals
Build signals are OVS datapath code compiling against the constant. Runtime signals are clone actions executing or skipping according to the supplied attribute.
