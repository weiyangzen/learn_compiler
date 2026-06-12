# Research: sources/linux/include/linux/crush/hash.h

## Purpose
This header declares CRUSH hash identifiers and hash helper functions used by Ceph placement calculations.

## Important APIs/data structures
It defines `CRUSH_HASH_RJENKINS1` and `CRUSH_HASH_DEFAULT`. APIs include `crush_hash_name()` and 32-bit hash helpers accepting one through five 32-bit inputs.

## Control flow
CRUSH mapping code selects a hash type and computes deterministic hash values from placement inputs such as object ids, replica positions, bucket ids, and attempts.

## Dependencies
It depends on `__u32` integer typedefs from Linux types available to includers.

## Integration points
The header integrates CRUSH bucket selection and rule execution with a stable hash algorithm contract.

## Risks
Hash output stability is essential for data placement. Changing the default or algorithm behavior would remap objects. Callers must pass inputs in the expected order for deterministic compatibility.

## Test/build signals
Known hash vectors and CRUSH placement vector tests are the main validation signals. Build coverage comes through Ceph CRUSH mapper users.
