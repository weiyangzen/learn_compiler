# Research: sources/linux/net/mac80211/tests/elems.c

## Purpose
`elems.c` is a KUnit suite for element parsing, focused on defragmenting nested EHT multi-link elements and per-STA profile fragments.

## Important APIs/data structures
- `mle_defrag()` is the single test case.
- `struct ieee80211_elems_parse_params` supplies link ID, AP direction, connection mode, frame type, start pointer, and length to `ieee802_11_parse_elems_full()`.
- The test builds an SKB containing an extension element for EHT multi-link, a basic MLE common-info area, one per-STA profile subelement, many dummy SSID elements inside that profile, and fragment elements.
- `ieee80211_fragment_element()` is used twice: once for the per-STA profile and once for the outer MLE.

## Control flow
The test allocates and pads an SKB, appends a synthetic multi-link element with a target link ID and oversized profile payload, fragments the profile and then the MLE, points parse parameters at the SKB payload, and calls the full element parser. It asserts that the parser returns either an error pointer or a valid result rather than NULL; for a valid parse it checks that `ml_basic`, `ml_basic_len`, `prof`, and `sta_prof_len` reflect successful reassembly of both fragmentation levels.

## Dependencies
The file depends on KUnit, SKB allocation helpers, `ieee80211_i.h`, unaligned little-endian stores, EHT multi-link constants, and parser helpers exported for KUnit testing.

## Integration points
This test covers the element parser path used by beacon/probe/association handling for EHT multi-link operation. It specifically validates that fragmented outer elements and fragmented nested per-STA profiles are reconstructed to the lengths later MLME code expects.

## Risks
The test uses artificial SSID subelements as filler inside a profile; it validates fragmentation mechanics rather than semantic correctness of real AP profiles. It treats error pointers as acceptable for the first broad non-NULL assertion, then only checks detailed fields when parsing succeeds. The expected length arithmetic is tightly coupled to current MLE/profile header sizes.

## Test/build signals
The suite registers as `mac80211-element-parsing`. A passing run indicates that nested MLE defragmentation still yields valid `ml_basic` and selected profile buffers for the tested layout.
