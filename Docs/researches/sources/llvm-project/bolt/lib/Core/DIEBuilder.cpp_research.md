# Research: sources/llvm-project/bolt/lib/Core/DIEBuilder.cpp

## Purpose

This file reconstructs mutable LLVM `DIE` trees from parsed `DWARFUnit`/`DWARFDie` data so BOLT can rewrite debug information after code layout changes. It clones compile units and type units, resolves DIE references, updates split-DWARF names and string offsets, computes final DIE offsets and abbreviations, and feeds DWARF v5 accelerator table generation.

## Important APIs and Data Structures

- `DIEBuilder::buildCompileUnits`, `buildTypeUnits`, and `buildDWOUnit` create the working `State` and populate it with units.
- `DIEBuilder::constructFromUnit` and `constructDIEFast` clone original DIE entries into allocated `DIE` objects.
- `DIEBuilder::cloneAttribute` dispatches by DWARF form into string, reference, block/expression, address, scalar, loclist, and signature clone helpers.
- `DIEBuilder::resolveDIEReference` and `cloneDieOffsetReferenceAttribute` handle intra-unit and cross-unit references.
- `DIEBuilder::cloneExpression` copies DWARF expressions and records base-type references that need patching after final offsets are known.
- `DIEBuilder::finish`, `finalizeDIEs`, `generateAbbrevs`, and `assignAbbrev` compute sizes, offsets, and abbreviation numbers.
- `DIEBuilder::updateDebugNamesTable` and `populateDebugNamesTable` integrate with `DWARF5AcceleratorTable`.
- State vectors/maps include `DUList`, `DWARFCUVector`, `DWARF4TUVector`, `DWARF5TUVector`, `CloneUnitCtxMap`, `UnitIDMap`, per-unit `DIEIDMap`, `AddrReferences`, and `LocWithReferencesToProcess`.

## Control Flow

Build entry points reset or prepare `State`, register valid units, and call `constructFromUnit` for each relevant compile/type unit. `constructFromUnit` walks the unit's debug-info entries with `extractFast`, maintains a parent stack, allocates/clones a `DIE`, attaches children, and records type DIEs when needed. Attribute cloning is form-driven: references may register extra units, string forms preserve offsets or inline strings, block forms may parse DWARF expressions, and expression references are deferred.

After all units are cloned, `finish()` performs a depth-first size and offset pass for DWARF4 type units first and then debug-info units. `updateDebugNamesTable()` walks finalized DIE trees to create accelerator entries and then calls `updateReferences()` so `DW_FORM_ref_addr` values and location-expression base-type references are rewritten to final offsets.

## Dependencies

The file depends on `BinaryContext`, `DebugData` writers, `DebugNames`, `ParallelUtilities`, LLVM DWARF readers (`DWARFUnit`, `DWARFDie`, `DWARFFormValue`, `DWARFTypeUnit`, `DWARFUnitIndex`, `DWARFExpression`), and LLVM `DIE` codegen structures. It uses `opts::Verbosity` for diagnostic detail and LLVM filesystem utilities when creating split-DWARF output directories.

## Integration Points

`DebugStrWriter` and `DebugStrOffsetsWriter` are used by `updateDWONameCompDir` to rewrite `DW_AT_dwo_name`, `DW_AT_GNU_dwo_name`, and `DW_AT_comp_dir`. `DWARF5AcceleratorTable` is populated after offsets are known and is informed about cross-CU references when `DW_AT_abstract_origin` or `DW_AT_specification` use `DW_FORM_ref_addr`. `BinaryContext::isValidDwarfUnit` filters units before cloning. Later emission code relies on the computed unit lengths, DIE offsets, and generated abbrev table.

## Risks

Reference handling is sensitive to malformed DWARF: invalid referenced DIEs are warned about and dropped, while some impossible states assert. Cross-CU lookup has a fast path over current vectors and a fallback over all compile units; incorrect sorting or unit registration can misresolve offsets. Expression rewriting pads ULEB references to four bytes to keep sizes stable, which is deliberate but form-sensitive. The assignment operators and state mutation patterns assume a single coherent build phase per builder state.

## Test and Build Signals

Build signals include successful compilation against LLVM DWARF APIs and no missing cases for supported forms. Tests should cover DWARF4 type units, DWARF5 type units in `.debug_info`, split-DWARF skeleton/DWO name rewriting, `DW_FORM_ref_addr` cross-CU references, `DW_OP_convert`/base-type references in expressions, and regenerated abbrev stability. Verbose runs can reveal leftover `DWARFDieAddressesParsed` entries or internal-dwarf warnings.
