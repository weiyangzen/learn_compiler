# Research: sources/llvm-project/libc/src/__support/wctype/CMakeLists.txt

## Purpose
Defines build targets for wide-character classification and case-mapping support.

## Important APIs/Data Structures
Targets include `perfect_hash_map`, `lower_to_upper`, `upper_to_lower`, and `wctype_classification_utils`.

## Control Flow
The file builds the perfect hash map support target with many utility dependencies, then maps lower/upper case tables as header libraries, and finally registers classification utilities as an object library.

## Dependencies
Depends on wchar/wint/size/stdint headers, libc CPP containers/utilities, OSUtil, math helpers, uint128, assertions, and config macros.

## Integration Points
Used by wide-character classification and transformation APIs such as `towupper` and related helpers.

## Risks
Generated case-mapping tables depend on the perfect hash map implementation. Missing OSUtil or math dependencies can break table support.

## Test/Build Signals
Build should verify lower and upper mapping table targets. Runtime tests should compare classification and case mapping against expected Unicode ranges.
