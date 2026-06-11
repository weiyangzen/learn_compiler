# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-local-var-span.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-local-var-span.cpp`
Purpose: large suite for converting local pointer variables to `std::span` and updating dependent operations. Important cases: `new[]` extents (constant, variable, placeholder), pointers to arrays, address-of single object, null initialization, explicit casts, unsupported multi-decls, macro overlap rules, signed-vs-unsigned subscripts, lambda captures, and propagation through raw-pointer calls. Integration role is the main local-variable hardening pipeline. Risks/study notes: many “CHECK-NOT” cases define current safety boundaries, especially around macros, aliases, and potentially negative indices.
