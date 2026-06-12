# Research: sources/llvm-project/libc/test/src/__support/wctype/wctype_classification_utils_test.cpp

## Purpose
Tests `lookup_properties` and `PropertyFlag` classification results for representative Unicode code points.

## Important APIs/Data Structures
Uses `LIBC_NAMESPACE::lookup_properties`, `PropertyFlag::{LOWER,UPPER,ALPHA,PUNCT,PRINT,CONTROL,SPACE,BLANK}`, and local `TestCase` arrays of code point/name/expected triples.

## Control Flow
Each test iterates a table of Unicode scalar values, casts to `wchar_t`, masks the returned property byte, and compares it to the expected boolean. Tests cover invalid code points and noncharacters with zero-property expectations, gated for `WCHAR_MAX > 0xFFFF` where needed.

## Dependencies
Includes `hdr/stdint_proxy.h`, `wctype_classification_utils.h`, and the unit-test framework.

## Integration Points
This is the focused table validation beneath higher-level `isw*` behavior and the mode-specific `wctype_utils` wrappers.

## Risks
Risks include platform `wchar_t` width, narrowing of supplementary-plane values, Unicode table drift, and classification choices for digits, CJK, noncharacters, and separator characters.

## Test/Build Signals
Passing signal is exact property-bit agreement for all listed ASCII, Latin, Greek, Cyrillic, Arabic, CJK, punctuation, spacing, control, invalid, and noncharacter cases.
