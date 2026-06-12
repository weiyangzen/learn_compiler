# Research: sources/linux/include/crypto/pcrypt.h

## Purpose
This header defines request embedding helpers for pcrypt, the parallel crypto wrapper built on padata.

## Important APIs and Data Structures
`struct pcrypt_request` embeds `struct padata_priv` followed by caller-private context. Helpers convert between `pcrypt_request` and `padata_priv` and return the private request context pointer.

## Control Flow
Pcrypt wraps a crypto request in `struct pcrypt_request`, submits the embedded padata work for parallel processing, and later recovers the pcrypt request from the padata pointer during serialization or completion.

## Dependencies
The header depends on container helpers, Linux crypto core, and `linux/padata.h`.

## Integration Points
Parallel crypto templates use this header to schedule work across CPUs while preserving crypto request state and callback data.

## Risks
The embedded layout is contract-critical; `padata_priv` must remain at the expected offset. Context lifetime must cover asynchronous padata completion, and callbacks must not access freed request memory.

## Test and Build Signals
Signals include pcrypt template builds, parallel crypto self-tests, CPU hotplug/padata stress, and correct completion ordering under concurrent requests.
