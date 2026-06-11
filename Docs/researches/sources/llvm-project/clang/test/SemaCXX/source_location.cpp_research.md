# Research: sources/llvm-project/clang/test/SemaCXX/source_location.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/source_location.cpp`
Comprehensive positive test for `__builtin_LINE`, `__builtin_COLUMN`, `__builtin_FILE`, `__builtin_FILE_NAME`, `__builtin_FUNCTION`, `__builtin_source_location`, and on MS builds `__builtin_FUNCSIG`, including default arguments, templates, lambdas, aggregate initialization, `#line`, out-of-line initialization, and constexpr/consteval evaluation. Important dependencies are the local `std::source_location` model and the included `"Inputs/source-location-file.h"`. Integration role is builtin semantics and constant-evaluation placement rules; main risk is location provenance, especially where default arguments and immediate invocations are evaluated.
