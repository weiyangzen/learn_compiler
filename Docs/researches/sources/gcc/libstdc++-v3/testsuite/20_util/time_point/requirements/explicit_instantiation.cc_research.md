# Research: sources/gcc/libstdc++-v3/testsuite/20_util/time_point/requirements/explicit_instantiation.cc

## Purpose
Confirms `std::chrono::time_point<std::chrono::system_clock>` supports explicit template instantiation.

## Important APIs/data structures
- Explicit instantiation declaration `template class std::chrono::time_point<std::chrono::system_clock>;`.

## Control flow
- The file contains a single explicit instantiation statement.
- Compilation succeeds only if the class template is complete and instantiable in that form.

## Dependencies
- Public header: `<chrono>`.

## Integration points
- Minimal structural coverage for template instantiation mechanics in chrono.
- Useful as a linker/interface sanity check for templates that might otherwise only be instantiated implicitly.

## Risks
- Extremely narrow: it does not test behavior, just the ability to instantiate.
- Failures here can be hard to contextualize because the file contains no auxiliary assertions.

## Test/build signals
- `// { dg-do compile { target c++11 } }`.
- Plain compile success is the full signal.
