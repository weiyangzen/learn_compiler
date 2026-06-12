# Research: sources/gcc/libstdc++-v3/src/c++11/cow-sstream-inst.cc

## Purpose
Builds the standard `stringstream` explicit-instantiation unit under the old copy-on-write string ABI.

## Important APIs/data structures
- Sets `_GLIBCXX_USE_CXX11_ABI 0`.
- Includes `sstream-inst.cc`, which contains the real explicit instantiation definitions.

## Control flow
- No standalone runtime logic; the file is an ABI-flavored wrapper around the shared instantiation source.
- Compile-time guard rejects builds without dual ABI.

## Dependencies
- Shared instantiation source `sstream-inst.cc`.
- Dual-ABI and extern-template build modes.

## Integration points
- `src/c++11/Makefile.am` adds an explicit rebuild dependency from `cow-sstream-inst` to `sstream-inst.cc`.
- Contributes old-ABI `sstream` symbols to the convenience library.

## Risks
- Missing this wrapper in dual-ABI/extern-template builds would leave old-ABI `stringstream` symbols uninstantiated.
- The behavior is entirely coupled to the included source and ABI macro state.

## Test/build signals
- Included through `extra_string_inst_sources` and only useful when explicit instantiation is enabled.
- Symbol-table checks for old-ABI `stringstream` instantiations are the main validation path.
