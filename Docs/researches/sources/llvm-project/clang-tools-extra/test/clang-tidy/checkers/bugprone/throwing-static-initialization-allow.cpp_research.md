# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/throwing-static-initialization-allow.cpp

## Purpose
This fixture tests the allow-list configuration of `bugprone-throwing-static-initialization`, which warns when static-storage initialization may throw but suppresses configured types.

## Important APIs/Data Structures
It defines throwing constructors for `S1`, `S1_Allow`, `ns::S1`, `ns::S1_Allow`, `ns::Template<N>`, `TemplateAllowed<T>`, and a throwing factory `getS1`.

## Control Flow
Global variables initialize these types. `S1 VarThrow` and `ns::Template<2> VarTempl` are expected warnings; variables whose type names match the configured allow-list are no-warning cases.

## Dependencies
The RUN line configures `AllowedTypes: "Allow;^ns::S1$;^ns::Template<1>$"` and compiles with `-fexceptions`.

## Integration Points
It validates regex/string matching for allowed types, namespace-qualified matching, template specialization matching, and static-storage-duration initialization analysis.

## Risks
Allow-list patterns can accidentally suppress too much or too little. Template specializations require exact type spelling to avoid hiding real throwing initializers.

## Test/Build Signals
Passing means only non-allowed throwing static initializers warn, while allowed constructor and factory-initialized globals remain silent.
