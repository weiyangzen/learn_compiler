# Research: sources/gcc/libstdc++-v3/src/c++98/cow-istream-string.cc

## Purpose
This file is a legacy-ABI wrapper for string-based istream extraction helpers. It exists to compile `istream-string.cc` against the copy-on-write `std::string` ABI instead of the default SSO ABI.

## Important APIs/Data Structures
- `#include "istream-string.cc"` is the key mechanism.
- `_GLIBCXX_USE_CXX11_ABI 0` is the only substantive configuration point.

## Control Flow
There is no independent control flow in this file. The build compiles the included implementation unit after forcing the old ABI macro, so all functions defined in `istream-string.cc` are emitted for the COW string ABI.

## Dependencies
- Depends entirely on `istream-string.cc`.
- Inherits that file's dependencies on `<istream>` and `<string>` through textual inclusion.

## Integration Points
- Provides old-ABI variants of string extraction and `getline` overloads so dual-ABI libstdc++ can expose both symbol families.
- Works only because the included implementation is ABI-parameterized by `_GLIBCXX_USE_CXX11_ABI`.

## Risks
- This file adds no logic of its own; correctness fully depends on the included implementation remaining ABI-clean under textual inclusion.
- Wrapper/inclusion patterns can obscure symbol ownership during debugging.

## Test/Build Signals
- Successful build should produce old-ABI versions of the `istream`/`string` extraction symbols.
- No standalone tests are embedded here; verification is by successful dual-ABI linking and symbol export behavior.
