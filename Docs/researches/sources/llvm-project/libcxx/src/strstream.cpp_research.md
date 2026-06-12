# Research: sources/llvm-project/libcxx/src/strstream.cpp

## Purpose
Implements deprecated `strstream` classes and `strstreambuf` for libc++ compatibility and ABI coverage.

## Important APIs/Data Structures
Key methods include `strstreambuf` constructors/destructor, `__init`, `freeze`, `str`, `pcount`, `overflow`, `pbackfail`, `underflow`, `seekoff`, and `seekpos`. State flags track dynamic, allocated, frozen, and constant buffers.

## Control Flow
Construction sets get/put areas from supplied buffers or dynamic mode. `overflow` grows dynamic buffers unless frozen, copies old contents, resets stream pointers, and appends. Putback and seek routines validate mode and adjust streambuf pointers.

## Dependencies
Uses `<strstream>`, `<algorithm>`, `<climits>`, `<cstdlib>`, `<cstring>`, libc++ assertions, unreachable utility, and macro hygiene.

## Integration Points
Provides out-of-line definitions declared by `<strstream>` and destructors for `istrstream`, `ostrstream`, and `strstream`.

## Risks
Manual streambuf pointer arithmetic, allocation ownership, frozen dynamic buffers, constant buffers, and seek boundaries are compatibility risks.

## Test/Build Signals
Signals include strstream construction, dynamic growth, freeze/`str()` ownership, putback, underflow, seek behavior, and ABI symbol tests.
