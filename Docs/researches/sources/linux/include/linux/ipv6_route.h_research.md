# Research: sources/linux/include/linux/ipv6_route.h

## Purpose
This small header defines IPv6 route preference encoding helpers. It translates route flag preference bits into the representation used by IPv6 router preference logic.

## Important APIs and Data Structures
The two macros are `IPV6_EXTRACT_PREF(flag)` and `IPV6_DECODE_PREF(pref)`. `IPV6_EXTRACT_PREF()` masks with `RTF_PREF_MASK` and shifts the value down by 27 bits. `IPV6_DECODE_PREF()` XORs with `2`, matching the encoded preference mapping noted in the comment: low, medium, and high.

## Control Flow
Callers pass route flags through `IPV6_EXTRACT_PREF()` to isolate encoded preference, then call `IPV6_DECODE_PREF()` when they need the decoded ordering value.

## Dependencies
The header includes `uapi/linux/ipv6_route.h`, where route flags such as `RTF_PREF_MASK` are defined.

## Integration Points
It integrates with IPv6 routing and router advertisement code that stores preference in route flags and later needs to compare or expose the decoded preference.

## Risks
The macros assume the UAPI bit layout and shift position remain stable. Misuse with non-route flag inputs returns meaningless values.

## Test/Build Signals
Build coverage comes from IPv6 routing users. Tests should check low, medium, and high route preference encodings against the UAPI flag constants and ensure no regressions in route selection or display.
