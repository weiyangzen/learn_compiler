# Research: sources/linux/include/crypto/null.h

## Purpose
This header defines constants for the kernel crypto null algorithm, which performs no encryption or hashing and is useful for plumbing and test paths.

## Important APIs and Data Structures
Constants specify zero key size, one-byte block size, zero digest size, and zero IV size.

## Control Flow
Null cipher/hash users rely on these constants when registering or using no-op transforms. No functions are declared because behavior is implemented by the corresponding null algorithm provider.

## Dependencies
The header has no external include dependencies beyond its include guard.

## Integration Points
The null algorithm integrates with crypto API tests, template plumbing, and protocol modes that allow an explicit no-op transform.

## Risks
Null crypto provides no confidentiality or integrity. It must not be selected accidentally in security-sensitive configurations, and size constants must be handled carefully by generic code that expects nonzero digest or IV lengths.

## Test and Build Signals
Signals include null algorithm registration, no-op transform self-tests, callers accepting zero key/digest/IV sizes, and absence of divide-by-zero or zero-length buffer assumptions.
