# Research: sources/linux/net/wireless/tests/fragmentation.c

## Purpose
`fragmentation.c` tests cfg80211 element defragmentation for normal elements, extension elements, chained fragment elements, and fragments at the end of an IE buffer.

## Important APIs/Data Structures
- Test cases use static byte arrays representing 802.11 IEs with `WLAN_EID_EXTENSION`, `WLAN_EID_EXT_EHT_MULTI_LINK`, and `WLAN_EID_FRAGMENT`.
- The tested API is `cfg80211_defragment_element()`.
- KUnit helpers allocate output buffers and verify returned lengths plus copied byte ranges.

## Control Flow
- `defragment_0()` verifies that an extension element with length 254 is not treated as fragmented.
- `defragment_1()` verifies a length-255 extension element consumes exactly the next fragment and stops before a later unrelated fragment.
- `defragment_2()` verifies multiple full fragments plus a short terminating fragment are concatenated.
- `defragment_at_end()` verifies a fragment at the end of the buffer is included correctly.
- The suite registers as `cfg80211-element-defragmentation`.

## Dependencies
- Includes `linux/ieee80211.h`, `net/cfg80211.h`, and KUnit.
- Depends on the `scan.c` implementation of `cfg80211_defragment_element()`.

## Integration Points
- Built into `cfg80211-tests` through the tests Makefile.
- Protects parsing code used by `scan.c` MLO handling and other extended IE consumers.

## Risks
- Tests cover selected positive cases but not every malformed buffer or `-ENOSPC` branch.
- The byte-array layout relies on exact IE length semantics; future spec changes around fragmentation could require updated fixtures.

## Test/Build Signals
- Enabled by `CONFIG_CFG80211_KUNIT_TEST`.
- KUnit suite name is `cfg80211-element-defragmentation`; failures indicate regressions in element boundary handling or copied payload layout.
