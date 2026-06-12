# Research: sources/linux/include/net/mpls_iptunnel.h

## Purpose
This header defines the MPLS lightweight tunnel encapsulation payload used by IP tunnel/lwtunnel code.

## Important APIs and Data Structures
`struct mpls_iptunnel_encap` stores the number of labels and a flexible array of encoded label entries. `mpls_lwtunnel_encap()` casts a `lwtunnel_state` data area to this MPLS-specific structure.

## Control Flow
Route setup allocates an lwtunnel state with MPLS encap data, fills `labels` and the variable label array, and transmit code retrieves it through `mpls_lwtunnel_encap()` to push the label stack.

## Dependencies
It depends on `net/lwtunnel.h`, MPLS encoded label entries, and route/lwtunnel lifetime management.

## Integration Points
The integration point is IP route lightweight tunnel infrastructure that carries MPLS label stacks as per-route encapsulation metadata.

## Risks
The flexible-array payload must be sized for the declared label count. Mis-sized lwtunnel state can overrun or truncate the label stack.

## Test and Build Signals
Build signals are MPLS IP tunnel/lwtunnel builds. Runtime signals include routes installing MPLS encap metadata and packets receiving the configured label stack.
