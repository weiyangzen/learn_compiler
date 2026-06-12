# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/badnames.cc

## Purpose
This compile-only test poisons a set of implementation-reserved or system-defined identifiers and then includes `<bits/stdc++.h>` to detect accidental use of forbidden names inside libstdc++ headers.

## Important APIs/Data Structures
There is no runtime API. The substantive mechanism is a long list of `#define` poison macros plus the final include of `<bits/stdc++.h>`, which forces many headers through the preprocessor under the poisoned environment.

## Control Flow
The compiler sees the poison macros first, then parses the aggregate libstdc++ header. Any library use of a poisoned identifier becomes a preprocessing or parse failure, so the test passes only if the headers avoid those spellings.

## Dependencies
Dependencies are the preprocessor, `<bits/stdc++.h>`, target filtering for x86_64 Linux, and `no_pch` test options.

## Integration Points
It integrates with the implementation-namespace discipline of libstdc++. The test catches accidental leakage of user/system-visible identifiers into internal parameter names, locals, and macros.

## Risks
The file is intentionally target- and environment-sensitive because reserved names differ across platforms. It can miss identifiers not listed here, and some failures might reflect system-header changes rather than libstdc++ regressions.

## Test/Build Signals
Compile-only dg signal: // { dg-do compile { target x86_64-*-linux* } }; // { dg-add-options no_pch }.
