# Research: sources/gcc/libstdc++-v3/config/os/qnx/qnx6.1/ctype_base.h

## Purpose
This header defines the QNX 6.1 `std::ctype_base` mapping between libstdc++ classification masks and the host C library's `ctype.h` bit flags. It is the contract that lets generic `std::ctype<char>` logic interpret QNX classification tables correctly.

## Important APIs / Data Structures
- `struct ctype_base` provides the non-instantiable base constants used by `std::ctype`.
- `typedef short mask` fixes the size and representation expected by QNX classification tables.
- `typedef const unsigned char* __to_type` captures the type of the QNX case-conversion tables.
- Constants such as `upper`, `lower`, `alpha`, `digit`, `space`, and `blank` map directly to QNX macros like `_UP`, `_LO`, `_XA`, `_DI`, `_SP`, and `_XB`.

## Control Flow
- There is no runtime logic here.
- The file defines compile-time constants that downstream `ctype<char>` methods use for bitwise classification tests.
- `blank` is exposed only for C++11 and later, via `#if __cplusplus >= 201103L`.

## Dependencies
- Depends on QNX 6.1 `ctype.h` macro definitions such as `_UP`, `_LO`, `_DI`, `_BB`, and related bit assignments.
- Depends on libstdc++ locale headers expecting `ctype_base::mask` to match the underlying table element type.

## Integration Points
- Consumed by `ctype_inline.h` and `ctype_configure_char.cc` in the same target directory.
- Used transitively by all `std::ctype<char>` users on QNX, including streams, locale-sensitive parsing, and character transformations.

## Risks
- If QNX changes the underlying `ctype.h` bit layout, these constants become stale and classification semantics break silently.
- The explicit `short` mask choice is ABI-significant; changing it would affect table layout and facet behavior.
- Derived masks such as `alpha`, `graph`, and `alnum` assume the host bits compose cleanly.

## Test / Build Signals
- Build success requires the QNX headers to expose the expected macro set.
- Locale and iostream tests that depend on character classes are the practical runtime signal.
- There are no self-checks ensuring the mapped constants still match current QNX headers.
