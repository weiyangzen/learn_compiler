# Research: sources/gcc/libstdc++-v3/src/c++98/strstream.cc

## Purpose
This file implements the deprecated `<strstream>` family: `strstreambuf`, `istrstream`, `ostrstream`, and `strstream`.

## Important APIs/Data Structures
- `strstreambuf` constructors, destructor, `freeze`, `str`, `pcount`
- Buffer-management methods `overflow`, `pbackfail`, `underflow`, `seekoff`, `seekpos`, `_M_alloc`, `_M_free`, `_M_setup`
- Wrapper stream classes `istrstream`, `ostrstream`, `strstream`
- Internal flags `_M_dynamic`, `_M_frozen`, `_M_constant`

## Control Flow
Important flows:
1. Dynamic constructors allocate an initial buffer and establish get/put areas.
2. `_M_setup()` configures buffer pointers for fixed or constant external buffers.
3. `overflow()` grows the buffer geometrically when possible, preserving get/put offsets.
4. `underflow()` extends the get area to the current put pointer when output has advanced beyond readable input.
5. `pbackfail()` supports putback, but refuses mutation for constant buffers.
6. `seekoff()` computes a target offset and repositions get and/or put pointers depending on mode and direction.
7. Wrapper stream classes simply initialize `basic_ios` with the embedded `strstreambuf`.

## Dependencies
- `<strstream>`, `<algorithm>`, `<new>`, `<stdlib.h>`, `<string.h>`, `<limits.h>`

## Integration Points
- Implements the deprecated standard header `<strstream>` for backward compatibility.
- Uses `basic_streambuf` primitives but manages its own resizable backing memory.

## Risks
- Deprecated component with bespoke memory ownership and pointer arithmetic.
- `freeze()` changes destruction semantics, making leaks or double-free mistakes easier for callers.
- Constant-buffer mode forbids mutation in ways that callers might not expect.

## Test/Build Signals
- Good tests cover dynamic growth, frozen buffers, seek behavior, putback semantics, read-after-write exposure through `underflow`, and fixed-buffer/constant-buffer modes.
