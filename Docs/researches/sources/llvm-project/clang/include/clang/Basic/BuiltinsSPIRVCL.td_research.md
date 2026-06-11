# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVCL.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVCL.td`
This file defines a few OpenCL-flavored SPIR-V builtins.

Important symbols/configuration:
- Includes `BuiltinsSPIRVBase.td`.
- Builtins:
  - `generic_cast_to_ptr_explicit`
  - `global_size`
  - `global_offset`
  - `subgroup_max_size`
- Uses explicit attribute lists, including `CustomTypeChecking` on the pointer cast helper.

Dependencies/integration role:
- Extends the shared SPIR-V builtin namespace with CL/runtime-query helpers.
- Depends on `SPIRVBuiltin` for spelling and default `NoThrow`.

Risks:
- `generic_cast_to_ptr_explicit` uses `void*(void*, int)` plus custom checking; the real semantic constraints are not encoded in the prototype.
- As in the base file, explicit `NoThrow` duplicates the base-class-added `NoThrow`.

Study notes:
- This file is intentionally narrow; it looks like a frontend convenience layer for runtime/environment queries rather than a broad instruction surface.
