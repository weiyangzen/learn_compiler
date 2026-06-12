# Research: sources/linux/net/netfilter/ipset/ip_set_bitmap_gen.h

## Purpose
This header is a macro template that generates the common variant implementation for bitmap-backed ipset types. It is included by bitmap concrete types after defining `MTYPE` and type-specific operations.

## Important APIs/Data Structures
- Token macros map `MTYPE` to generated functions such as `mtype_add`, `mtype_del`, `mtype_test`, `mtype_list`, `mtype_gc`, and `mtype_destroy`.
- Bitmap set storage uses a `members` bitset plus an extension array addressed through `get_ext(set, map, id)`.
- Generated `struct ip_set_type_variant mtype` provides `.kadt`, `.uadt`, `.adt`, `.destroy`, `.flush`, `.head`, `.list`, `.same_set`, and `.cancel_gc`.

## Control Flow
Concrete type code validates input and computes an element ID, then calls generated add/delete/test functions through the variant table. Add initializes extensions, sets timeouts/counters/comments/skbinfo, activates the bit, and increments `set->elements`. Delete clears the bit, destroys extensions, and decrements counts. Listing scans bitmap IDs under RCU and emits non-expired elements. Timeout-enabled sets start a timer that scans and removes expired entries under the set lock.

## Dependencies
The template requires type-specific functions and structs named through `MTYPE`: `do_test`, `gc_test`, `do_add`, `do_del`, `do_list`, `do_head`, `same_set`, and packet/user ADT adapters. It depends on ipset extension helpers from `ip_set_core.c`, timer APIs, RCU read locking, and bitmap bit operations.

## Integration Points
`ip_set_bitmap_ip.c`, `ip_set_bitmap_ipmac.c`, and `ip_set_bitmap_port.c` include this template to produce their `ip_set_type_variant`. The generated variant is assigned to `set->variant` during each type's create path.

## Risks
The template assumes element IDs are already range-checked by concrete adapters. Extension lifetime is sensitive: comment/skbinfo/counter/timeout data must be destroyed when elements are overwritten, deleted, expired, flushed, or destroyed. `IP_SET_BITMAP_STORED_TIMEOUT` changes incomplete-element timeout semantics for `bitmap:ip,mac`.

## Test/Build Signals
Compile each bitmap type with and without timeout/counter/comment/skbinfo options. Runtime signals include add/delete/test/list behavior, timeout garbage collection, range rejection, flush cleanup, and RCU-safe listing while elements are updated.
