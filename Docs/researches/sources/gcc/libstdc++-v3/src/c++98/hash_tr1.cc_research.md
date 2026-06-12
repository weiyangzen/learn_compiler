# Research: sources/gcc/libstdc++-v3/src/c++98/hash_tr1.cc

## Purpose
This file defines TR1 hash specializations for legacy-ABI strings and incorporates the auxiliary `long double` hash implementation.

## Important APIs/Data Structures
- `std::tr1::hash<string>::operator()(string) const`
- `std::tr1::hash<const string&>::operator()(const string&) const`
- Wide-character equivalents for `wstring`
- `_Fnv_hash::hash(...)` as the byte hashing primitive
- Inclusion of `hash-long-double-tr1-aux.cc`

## Control Flow
There is no branching-heavy runtime logic. Each string specialization forwards to `_Fnv_hash::hash` on the underlying character buffer:
- `string`: `data()` plus `length()`
- `wstring`: byte length multiplied by `sizeof(wchar_t)`
The string specializations are omitted when `_GLIBCXX_LONG_DOUBLE_COMPAT_IMPL` is active.

## Dependencies
- `_GLIBCXX_USE_CXX11_ABI 0` forces classic string ABI.
- `<string>` and `<tr1/functional>`
- Textual inclusion of `hash-long-double-tr1-aux.cc`

## Integration Points
- Part of libstdc++'s TR1 support surface.
- Supplies hashing for legacy `basic_string` instantiations and pulls in `long double` hashing in the same TU.

## Risks
- ABI is fixed to old `std::string`, so symbol partitioning matters in dual-ABI builds.
- Uses pass-by-value in the specialization signatures as declared by the TR1 interface; that is acceptable but not minimal-cost.
- Inclusion of another `.cc` file increases maintenance coupling.

## Test/Build Signals
- Build success confirms `_Fnv_hash` and TR1 declarations remain compatible.
- Runtime validation would focus on stable hashes for strings and portable handling of wide strings and long doubles.
