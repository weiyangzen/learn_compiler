# Research: sources/llvm-project/libc/src/__support/macros/CMakeLists.txt

## Purpose
Declares CMake header-library targets for libc's macro support layer.

## Important APIs/Data Structures
- Registers `config`, `attributes`, `optimization`, `sanitizer`, `null_check`, `macro_utils`, and `is_defined` header libraries.
- Adds the `properties` subdirectory before declaring macro libraries that depend on property headers.

## Control Flow
- The file is declarative and uses `add_header_library` blocks with explicit `HDRS` and `DEPENDS`.
- Dependency edges connect macro headers to compiler/architecture properties and local macro helpers.

## Dependencies
- `config` depends on architecture and compiler properties.
- `null_check` depends on config and optimization; `is_defined` depends on macro utils and libc `cpp::string_view`.

## Integration Points
- Feeds the libc build graph so support headers can be depended on precisely by other targets.
- The nested properties directory provides target/compiler/type detection for the broader macro layer.

## Risks
- Missing dependencies can cause non-hermetic header compilation hidden by transitive includes.
- Target names are consumed by many CMake files, so renaming has wide build impact.

## Test/Build Signals
- CMake configure should expose every listed header-library target.
- Dependency validation should compare each header's includes against the declared `DEPENDS` entries.
