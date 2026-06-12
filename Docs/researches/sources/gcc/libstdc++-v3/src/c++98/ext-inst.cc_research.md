# Research: sources/gcc/libstdc++-v3/src/c++98/ext-inst.cc

## Purpose
This file explicitly instantiates selected static members and helper functions for `__gnu_cxx::rope`, ensuring key rope symbols are emitted in the library rather than left entirely to header instantiation.

## Important APIs/Data Structures
- `rope<char, std::allocator<char>>::_S_min_len`
- `rope<char, std::allocator<char>>::_S_fetch(...)`
- Wide-character equivalents under `_GLIBCXX_USE_WCHAR_T`
- Anonymous-namespace constant `min_len = __detail::_S_max_rope_depth + 1`

## Control Flow
There is no runtime control flow. The file emits explicit template instantiations for rope static data and fetching helpers. Wide-character symbols are conditionally added when wide-character support is enabled.

## Dependencies
- `<ext/rope>` supplies rope internals, `_Rope_RopeRep`, and `__detail::_S_max_rope_depth`.

## Integration Points
- Supports the SGI-derived rope extension in `__gnu_cxx`.
- Centralizes symbol emission for core rope internals that multiple users might otherwise instantiate redundantly.

## Risks
- Because this is explicit-instantiation glue, mismatches between header declarations and instantiated definitions would surface as linkage or ODR problems.
- Only the named members are covered; other rope functionality still depends on header-driven instantiation.

## Test/Build Signals
- Build success confirms the rope internals remain instantiable for the configured character types.
- Linkage against rope-using code is the real validation signal.
