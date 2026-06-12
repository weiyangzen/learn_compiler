# Research: sources/linux/net/netfilter/nft_objref.c

## Purpose
`nft_objref.c` implements the `objref` expression, invoking stateful nft objects either by immediate object name/type or by looking up an object from a set map.

## Important APIs/data structures
Immediate references store a `struct nft_object *` directly in expression private data. Map references use `struct nft_objref_map` with set, source register, and binding. Key functions are `nft_objref_eval()`, `nft_objref_init()`, `nft_objref_map_eval()`, `nft_objref_map_init()`, and `nft_objref_validate_obj_type()`.

## Control flow
The select path chooses map ops when set source register plus set name/id is present, or immediate ops when object name/type is present. Immediate init looks up the object in the next generation and increments its use count. Evaluation calls the referenced object's `eval()` method. Map init looks up an object set, validates source key register, binds the set, and evaluation performs set lookup with catchall fallback before dereferencing the object extension and calling its eval method. Deactivate/activate manage object use counts or set bindings.

## Dependencies
The file depends on nf_tables object lookup, object use counters, set object extensions, `nft_set_do_lookup()` from `nft_lookup.c`, catchall lookup, and hook validation for special object types.

## Integration points
It registers expression name `objref`. It allows named counters, limits, connlimit, helpers, secmarks, and other nft objects to be invoked from rules, including keyed object maps.

## Risks
Use-count handling differs between immediate and map references and must match transaction phases. `NFT_OBJECT_SYNPROXY` has family/hook restrictions enforced here. Missing object map entries break rule evaluation. Object set type validation must prevent invoking incompatible object kinds.

## Test/build signals
Tests should cover immediate object references, object maps, catchall map entries, missing map keys, activation/deactivation on transaction abort, synproxy hook validation, and dump output for both reference forms.
