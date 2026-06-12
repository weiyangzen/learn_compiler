# Research: sources/llvm-project/libc/src/__support/CPP/new.h

## Purpose
Provides libc-internal placement new, aligned allocation type declarations, `cpp::launder`, and delete operator declarations.

## Important APIs/Data Structures
Defines `std::align_val_t`, `cpp::launder`, inline placement `operator new`/`new[]`, delete linkage macro `DELETE_NAME`, and declarations for delete operator overloads.

## Control Flow
Placement new returns the supplied pointer. Delete functions are declared here and defined in `new.cpp` with special linkage names for libc-internal use.

## Dependencies
Depends on allocation proxy headers, support common/macros, compiler properties, and `<stddef.h>`.

## Integration Points
Included by libc sources needing placement new or delete while avoiding dependency on hosted `<new>`.

## Risks
Defining names in namespace `std` is intentionally narrow but sensitive. Linkage macro mistakes can leak replacement delete symbols globally.

## Test/Build Signals
CMake object target `new` includes this header and `new.cpp`; compile signal includes availability of `__builtin_launder`.
