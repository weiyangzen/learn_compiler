# Research: sources/gcc/libstdc++-v3/src/c++11/cow-system_error.cc

## Purpose
This file bridges `<system_error>` across libstdc++'s dual string ABIs. It lets `error_category` implementations that still expose classic COW `std::string` messages return them as `__sso_string`.

## Important APIs/Data Structures
The only definition here is `error_category::_M_message(int) const`, which returns `__sso_string`. It calls the virtual `message(int)` API, stores that result in an old-ABI `string`, and then constructs the SSO wrapper from `c_str()` and `length()`.

## Control Flow
Runtime flow is simple: call `this->message(i)`, copy the text into a temporary classic string, then materialize the ABI-neutral `__sso_string` return object. There are no branches besides the compile-time ABI guard.

## Dependencies
The file includes `<system_error>` after temporarily redefining `__cow_string`, ensuring the right string internals are visible for this ABI bridge. It depends on the `__sso_string` support type exported elsewhere in the same source subtree.

## Integration Points
This method is part of `std::error_category`, so it feeds any higher-level code that wants an SSO-backed message while the category itself still implements the classic interface. It is an internal compatibility seam rather than a user-facing feature.

## Risks
The conversion path assumes `message(i)` returns a stable null-terminated buffer and length pair compatible with `__sso_string` construction. If string layout assumptions or helper types drift, this small function becomes an ABI fault line.

## Test/Build Signals
Builds must enable dual ABI and compile this file with `_GLIBCXX_USE_CXX11_ABI=0`. Good signals are successful linking of `std::system_error` code across mixed ABI consumers and correct message text round-tripping.
