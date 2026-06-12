# Research: sources/gcc/libiberty/cp-demint.c

## Purpose
`cp-demint.c` implements helper APIs for constructing and extracting `demangle_component` trees without pulling in the entire top-level demangler entry-point set. It is effectively the component-interface companion to `cp-demangle.c`.

## Important APIs/Data Structures
- Component-construction helpers:
  - `cplus_demangle_fill_component`
  - `cplus_demangle_fill_builtin_type`
  - `cplus_demangle_fill_operator`
- Parse-to-tree helper:
  - `cplus_demangle_v3_components`
- Shared data/contracts imported from `cp-demangle.h`:
  - `struct d_info`
  - `cplus_demangle_builtin_types`
  - `cplus_demangle_mangled_name`
  - `cplus_demangle_type`
  - `D_BUILTIN_TYPE_COUNT`

## Control Flow
- `cplus_demangle_fill_component` validates whether a requested `demangle_component_type` is allowed to have zero, one, or two subtrees. It then writes `type`, `left`, `right`, and resets the printing/counting flags.
- `cplus_demangle_fill_builtin_type` looks up a textual builtin type name against `cplus_demangle_builtin_types`, then stores a pointer to the matching table entry in the component.
- `cplus_demangle_fill_operator` performs the same pattern for operator names, matching both spelled name and argument count against `cplus_demangle_operators`.
- `cplus_demangle_v3_components` classifies input as a mangled name or type, initializes `d_info`, heap-allocates the component and substitution arrays, dispatches into the shared parser in `cp-demangle.c`, validates full consumption when `DMGL_PARAMS` is set, and returns the component root while handing ownership of the component array back through `mem`.

## Dependencies
- Includes `config.h` when available, standard `stdlib.h`/`string.h`, and libiberty headers `ansidecl.h`, `libiberty.h`, `demangle.h`, `cp-demangle.h`.
- Depends directly on parser tables and entry points implemented in `cp-demangle.c`.
- Uses `malloc`/`free`, unlike the stack-allocated parsing path used inside some `cp-demangle.c` entry points.

## Integration Points
- Serves callers that want a reusable component tree instead of a finished demangled string.
- Its component-filling helpers must stay consistent with the `demangle_component` type system defined in `demangle.h` and consumed by the printer in `cp-demangle.c`.
- The higher-level dispatcher in `cplus-dem.c` does not call this file directly, but external tooling built on libiberty may use it to inspect or transform demangled structures before printing.

## Risks
- The switch in `cplus_demangle_fill_component` is effectively a whitelist of structurally valid component types. When new component variants are introduced elsewhere, forgetting to update this switch creates hard-to-diagnose partial API support.
- `cplus_demangle_v3_components` transfers ownership through the `mem` out-parameter and frees only the substitution array internally. Callers must understand that memory contract or they will leak components.
- Operator and builtin-type lookup are linear scans over shared tables. That is fine for library-scale use, but edits that desynchronize names, lengths, or arities will silently break tree construction.

## Test/Build Signals
- Successful builds require this file and `cp-demangle.c` to agree on shared declarations and table contents.
- Good functional signals include:
  - creating valid two-child and one-child component shapes,
  - rejecting invalid shape combinations,
  - converting `_Z...` symbols into trees,
  - converting standalone types only when `DMGL_TYPES` is enabled.
- Memory-management tests are important here because this file explicitly allocates component storage for the caller.
