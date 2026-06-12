# Research: sources/gcc/libstdc++-v3/src/c++11/cow-string-inst.cc

## Purpose
Builds the explicit `std::string` instantiation unit under the old copy-on-write ABI and adds old-ABI `random_device` string-taking initializers.

## Important APIs/data structures
- Sets `_GLIBCXX_USE_CXX11_ABI 0` and includes `string-inst.cc`.
- Defines `random_device::_M_init(const std::string&)` and `_M_init_pretr1(const std::string&)` as wrappers over the `const char*`/length initializer.

## Control flow
- Rejects non-dual-ABI builds.
- The included `string-inst.cc` provides explicit template instantiations.
- The two `random_device` helpers simply forward `token.c_str()` and `token.length()` to the lower-level initializer.

## Dependencies
- Shared instantiation source `string-inst.cc`.
- `<random>` for `random_device`.
- Dual-ABI and extern-template build modes.

## Integration points
- `src/c++11/Makefile.am` tracks `cow-string-inst` as an old-ABI instantiation wrapper with explicit rebuild dependency on `string-inst.cc`.
- Ensures old-ABI string overloads remain linkable for `random_device` and core string templates.

## Risks
- Missing these wrappers would create ABI holes specifically around old-ABI `std::string` consumers.
- The forwarding helpers assume the lower-level token initializer remains the canonical implementation.

## Test/build signals
- Included via `extra_string_inst_sources` when dual ABI is enabled.
- Validation is mainly symbol availability and successful linkage of binaries using old-ABI `random_device` string overloads.
