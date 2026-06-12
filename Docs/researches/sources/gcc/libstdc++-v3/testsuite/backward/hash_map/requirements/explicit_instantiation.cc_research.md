# Research: sources/gcc/libstdc++-v3/testsuite/backward/hash_map/requirements/explicit_instantiation.cc

## Purpose
- Compile-only check that the backward `__gnu_cxx::hash_map<int, char>` template can be explicitly instantiated.

## Important APIs/Data Structures
- Single payload line: `template class __gnu_cxx::hash_map<int, char>;`.
- No runtime logic or helper state.

## Control Flow
- The compiler instantiates the container specialization and succeeds if declarations and dependent types are complete.

## Dependencies
- Depends only on `<hash_map>`.
- dg options disable deprecation warnings because the API is intentionally old.

## Integration Points
- Guards template completeness for legacy code that explicitly instantiates backward containers in dedicated translation units.

## Risks
- Does not check emitted ABI details, member usability, or runtime operations.

## Test/Build Signals
- `dg-do compile` plus the explanatory comment about explicit instantiation make the file’s build-only role explicit.
