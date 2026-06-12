# Research: sources/linux/fs/ocfs2/ocfs2_lockingver.h

## Purpose
`ocfs2_lockingver.h` defines the OCFS2 cluster locking protocol version advertised/checked by the DLM glue layer. It centralizes the major and minor version constants for lock-protocol compatibility.

## Important APIs/Data Structures
- `OCFS2_LOCKING_PROTOCOL_MAJOR` is `1`.
- `OCFS2_LOCKING_PROTOCOL_MINOR` is `0`.
- The comment documents version `1.0` as the initial locking version from OCFS2 1.4.

## Control Flow
This header has no executable control flow. The constants are consumed by locking setup/compatibility checks elsewhere.

## Dependencies
The file is self-contained and only uses include guards.

## Integration Points
- DLM/cluster stack setup code includes these constants to negotiate or validate OCFS2 locking compatibility.
- The values must remain consistent across nodes participating in the same clustered filesystem.

## Risks
- Changing the major/minor values without corresponding protocol changes and compatibility handling can make nodes reject each other or, worse, accept incompatible locking semantics.
- Since the file contains only constants, consumers must implement the actual comparison and failure behavior correctly.

## Test/Build Signals
- Build signals are include success wherever locking version constants are referenced.
- Runtime signals include clustered mount compatibility checks and clear failure when a node uses an incompatible locking protocol.
