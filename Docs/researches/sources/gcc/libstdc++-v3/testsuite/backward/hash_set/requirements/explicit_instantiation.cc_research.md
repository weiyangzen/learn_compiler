# Research: sources/gcc/libstdc++-v3/testsuite/backward/hash_set/requirements/explicit_instantiation.cc

## Purpose
- Compile-only explicit-instantiation check for `__gnu_cxx::hash_set<int>`.

## Important APIs/Data Structures
- Single template-instantiation statement for the legacy container specialization.

## Control Flow
- No runtime flow; success is the compiler’s ability to instantiate the type.

## Dependencies
- Depends on `<hash_set>` and suppresses deprecation warnings through dg options.

## Integration Points
- Supports legacy build patterns that keep template instantiations in standalone source files.

## Risks
- Narrow coverage limited to template completeness.

## Test/Build Signals
- `dg-do compile` and the file comment explicitly identify this as an instantiation-only build check.
