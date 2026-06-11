# Research: sources/llvm-project/clang/lib/Lex/ModuleMap.cpp

Source group: `group-004947-a52749ea9cad`
Grouped report: `Docs/researches/groups/group-004947-a52749ea9cad_research.md`

## `sources/llvm-project/clang/lib/Lex/ModuleMap.cpp`
Purpose: core implementation of Clang’s module map system: parsing results are turned into `Module` objects, headers are resolved and classified, inferred modules/frameworks are created, and include/module-use diagnostics are enforced.

Important symbols and behavior:
- Header-role conversion helpers: `headerRoleToKind`, `headerKindToRole`, `isModular`.
- Module reference resolution: `resolveModuleId`, `resolveExport`, `resolveUses`, `resolveConflicts`.
- Header lookup/resolution:
  - `findHeader` searches absolute paths, normal module-relative paths, and framework `Headers` / `PrivateHeaders`.
  - `resolveHeader` records umbrella headers or adds resolved headers; missing required headers can mark a module unavailable.
  - `resolveAsBuiltinHeader` maps eligible system headers to Clang builtin headers.
  - lazy stat-based deferral via `addUnresolvedHeader`, `LazyHeadersBySize`, `LazyHeadersByModTime`, and `resolveHeaderDirectives`.
- Ownership and diagnostics:
  - `findKnownHeader`, `findModuleForHeader`, `findAllModulesForHeader`.
  - `diagnoseHeaderInclusion` enforces private-header access, `use` declarations, and non-modular include warnings/errors.
  - `diagnoseDuplicateHeaderOwnership` reports competing explicit/umbrella owners across top-level modules.
- Module creation/inference:
  - ordinary creation via `findOrCreateModule`, `createModule`.
  - C++20 module-unit variants: global/private fragments, interface unit, implementation unit, header unit.
  - inferred umbrella-driven submodules in `findOrCreateModuleForHeaderInUmbrellaDir`.
  - inferred framework modules in `inferFrameworkModule`, including automatic umbrella/header discovery and default link inference.
- Module map parsing/load pipeline:
  - `parseModuleMapFile` stores parsed ASTs and collects extern module references.
  - `findOrLoadModule` lazily materializes a named parsed module through `ModuleMapLoader`.
  - second `parseAndLoadModuleMapFile` parses and immediately loads.
- `ModuleMapLoader` applies parsed AST nodes to `ModuleMap`, handling module declarations, `requires`, headers, umbrella dirs, exports, `export_as`, `use`, `link`, config macros, conflicts, inferred-module syntax, and private-module naming diagnostics.

Dependencies:
- Heavy use of `SourceManager`, `FileManager`, `HeaderSearch`, `DiagnosticsEngine`, `LangOptions`, `TargetInfo`, VFS/path utilities, and parsed AST nodes from `modulemap::parseModuleMap`.
- Depends on `Module` APIs for availability, exports, uses, umbrella state, submodule lookup, and build-mode checks.

Integration role:
- This is the preprocessor/module boundary manager: it maps filesystem/modulemap declarations into semantic modules and mediates include-to-module ownership.
- Also bridges Clang modules and C++20 module-unit bookkeeping visible in this file.

Risks:
- Very stateful: correctness depends on consistent updates to `Headers`, `UmbrellaDirs`, `ParsedModules`, lazy-header maps, and module availability flags.
- Inference behavior is path- and filesystem-sensitive; canonicalization/symlink hacks are intentional but subtle.
- Diagnostics and ownership resolution can change based on availability, privacy, textual/excluded roles, and top-level-vs-private module conventions.
- Loader redefinition skipping has many special cases (`AST`, inferred, framework, main-input reload, same-location), so regression risk is high around duplicate module definitions.

Study notes:
- Read in layers: header resolution, module creation/inference, diagnostics, then loader.
- The `ModuleMapLoader` methods are the best map from parsed syntax to semantic effects.
- Pay attention to “lazy resolution” paths; the module map may not eagerly stat or resolve every header.
