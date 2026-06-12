# Research: sources/linux/fs/nfsd/current_stateid.h

## Purpose
This header declares helpers for managing the NFSv4 compound "current stateid" in NFSD. Certain NFSv4 operations set a current stateid that later operations in the same compound can consume.

## Important APIs/data structures
- `clear_current_stateid` resets current state in `struct nfsd4_compound_state`.
- Setter helpers cover open downgrade, open, lock, and close operations.
- Getter helpers cover open downgrade, delegation return, free stateid, setattr, close, locku, read, and write operations.
- All operation-specific helpers exchange data through `union nfsd4_op_u`.

## Control flow
The header has no implementation flow. In compound processing, operation handlers call setters after producing stateids and getters before consuming stateids from operation arguments, allowing protocol-defined `current stateid` substitution.

## Dependencies
It depends on NFSD state definitions and NFSv4 XDR operation union definitions.

## Integration points
NFSD NFSv4 procedure processing and generated/manual XDR operation handling include this header when handling stateid-bearing operations.

## Risks
Incorrect current stateid propagation breaks NFSv4 compound semantics and can authorize the wrong open/lock/delegation state. Adding new stateid-bearing operations requires coordinated helper updates.

## Test/build signals
Build signal is NFSv4 NFSD compilation. Runtime validation should use NFSv4 compounds that set and consume current stateid across OPEN, LOCK, READ, WRITE, SETATTR, CLOSE, and delegation operations.
