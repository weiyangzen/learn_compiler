# Research: sources/linux/drivers/pcmcia/cistpl.c

## Purpose
This file implements low-level and high-level parsing for 16-bit PCMCIA Card Information Structure tuples. It maps CIS memory, caches reads, supports fake CIS replacement, iterates tuple chains and long links, parses tuple payloads into `cisparse_t`, validates CIS sanity, and exposes the socket `cis` sysfs binary attribute.

## Important APIs/data structures
- Low-level accessors include `pcmcia_read_cis_mem()`, `pcmcia_write_cis_mem()`, `release_cis_mem()`, `destroy_cis_cache()`, `verify_cis_cache()`, and `pcmcia_replace_cis()`.
- Tuple iterators include `pccard_get_first_tuple()`, `pccard_get_next_tuple()`, and `pccard_get_tuple_data()`.
- Parser entry point `pcmcia_parse_tuple()` dispatches to tuple-specific parsers for device, checksum, longlink, version, JEDEC, MANFID, FUNCID, FUNCE, CONFIG, CFTABLE, geometry, organization, and format tuples.
- `pccard_validate_cis()` checks whether a card has plausible device/config and identity tuples.
- `pccard_cis_attr` exposes raw CIS extraction and replacement through sysfs.

## Control flow
CIS reads go through `read_cis_cache()`: reject CardBus, prefer `fake_cis` if present, return exact cached reads when available, otherwise map card memory with `set_cis_map()`, read bytes, and cache the result. Tuple iteration starts at common memory offset zero, optionally follows multifunction long links, handles null/end/link tuples, follows attribute/common/indirect links, and stops at desired tuple or `MAX_TUPLES`. Tuple data reads use the tuple's current space and offset. Parsing validates tuple lengths and converts compact CIS encodings for power, timing, I/O, memory, and IRQ descriptors. Validation destroys old cache, checks for required device/config and identity information, counts tuples, rejects excessive reserved tuples, and clears cache on failure. Sysfs reads validate/extract up to 0x200 bytes; sysfs writes pass lockdown checks, install replacement CIS, and trigger requery.

## Dependencies
The file depends on PCMCIA CIS/socket headers, memory-window callbacks from socket drivers, resource allocation through `pcmcia_find_mem_region()`, I/O mapping, unaligned helpers, security lockdown, module parameters, and internal socket state from `cs_internal.h`.

## Integration points
`ds.c` uses CIS validation, tuple reading, fake-CIS replacement, and sysfs `cis`. `pcmcia_cis.c` wraps these lower-level iterators for driver-facing APIs. `pcmcia_resource.c` uses low-level CIS memory access for configuration registers. Socket drivers supply `set_mem_map()` and `map_size`, and resource ops supply dynamic memory windows when static mapping is absent.

## Risks
CIS parsing must tolerate broken cards while avoiding endless chains, hence `MAX_TUPLES` and link-target verification. Cache entries are exact-match only; callers reading different lengths may cause repeated hardware reads. Fake CIS replacement bypasses card data and changes function enumeration. Attribute-memory addressing doubles offsets, and indirect access uses special CISREG registers, making map flags and `cis_width` important.

## Test/build signals
Build into the `pcmcia` module. Runtime signals include successful card validation, populated product/manufacturer/config information in `ds.c`, readable socket `cis` sysfs data, successful fake-CIS firmware/sysfs replacement, and resume-time `verify_cis_cache()` distinguishing same versus replaced cards.
