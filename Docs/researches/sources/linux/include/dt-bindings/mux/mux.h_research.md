# Research: sources/linux/include/dt-bindings/mux/mux.h

## Purpose
Provides generic multiplexer idle-state constants for mux-controller bindings.

## Important APIs/Data Structures
The file defines `MUX_IDLE_AS_IS` and `MUX_IDLE_DISCONNECT` as negative sentinel values.

## Control Flow
Mux consumer or controller DTS properties use these sentinels to describe what state the mux should take when idle; mux framework code interprets them specially rather than as normal channel numbers.

## Dependencies
Self-contained; depends on the generic Linux mux-controller binding convention.

## Integration Points
Integrated by mux-controller DTS nodes and drivers that implement idle-state behavior.

## Risks
The constants are negative to avoid colliding with real mux states. Treating them as unsigned values or normal channel IDs would produce invalid idle behavior.

## Test/Build Signals
Signals include schema acceptance of idle-state properties and runtime observation that the mux either holds its last state or disconnects as configured.
