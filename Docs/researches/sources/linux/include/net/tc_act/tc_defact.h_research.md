# Research: sources/linux/include/net/tc_act/tc_defact.h

## Purpose
Defines a generic/default TC action private container for actions that carry opaque data.

## Important APIs/data structures
`struct tcf_defact` embeds `struct tc_action`, a data length `tcfd_datalen`, and a pointer `tcfd_defdata`. `to_defact()` casts a generic action pointer to this type.

## Control flow
The action implementation allocates or updates opaque data, records its length, and uses the generic TC action lifecycle for execution, dump, and destruction.

## Dependencies
Depends only on `net/act_api.h` for the base TC action structure and lifecycle.

## Integration points
Provides a private-state shape for simple TC actions that do not need a specialized header contract beyond a data blob.

## Risks
The header does not encode ownership of `tcfd_defdata`; implementations must free and copy it consistently. Length and pointer must stay synchronized to avoid overreads in dump or execution paths.

## Test/build signals
Build coverage comes from actions using the default action container. Runtime signals are correct action creation, dump output, replacement, and cleanup of private data.
