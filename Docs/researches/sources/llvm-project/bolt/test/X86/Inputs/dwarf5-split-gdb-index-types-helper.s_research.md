# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-split-gdb-index-types-helper.s

## Purpose
This assembly fixture models the helper translation unit for a DWARF5 split-DWARF and GNU gdb-index type test. It provides a small executable function, skeleton compile-unit metadata, `.dwo` debug information, public-name/type accelerator sections, and a type unit so BOLT tests can verify that rewriting preserves split-DWARF type references and gdb-index-visible type names.

## Important APIs/Data Structures
The only code symbol is `_Z3foov`, a C++ `foo()` function with a normal x86-64 frame and line-table coverage. Debug data is the core surface: `.debug_info` contains a skeleton `DW_TAG_compile_unit`; `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_str.dwo`, and `.debug_str_offsets.dwo` carry split-unit payloads; `.debug_addr` supplies an indexed address table; `.debug_gnu_pubnames` exposes `foo`; and `.debug_gnu_pubtypes` exposes `Foo2a`, `int`, `char`, and `Foo3`. The type metadata uses DWARF5 forms such as `DW_FORM_strx1`, `DW_FORM_addrx`, `DW_FORM_ref_sig8`, and `DW_AT_dwo_name`.

## Control Flow
Runtime control flow is intentionally simple: `_Z3foov` establishes a frame, initializes stack storage for a local type/value shape, and returns. The debug control flow is richer: the skeleton CU points to split-DWARF string/address bases, while the `.dwo` sections describe types and the function DIE; pubnames/pubtypes then provide the lookup tables that downstream gdb-index generation or validation consumes.

## Dependencies
The fixture depends on x86-64 ELF assembler semantics, DWARF5 section encodings, split-DWARF `.dwo` conventions, GNU public-name/public-type sections, and C++ Itanium mangling. It has no source-level include dependency in this file; any pairing with a main object is done by the surrounding BOLT test.

## Integration Points
This file integrates with companion split-DWARF type fixtures, especially the corresponding main translation unit, by contributing the helper-side type signatures and public type names. BOLT debug-info rewriting must keep the skeleton CU, address table, dwo name, and pubtype DIE offsets mutually consistent after code movement.

## Risks
The main risk is offset drift: small changes to abbrev layouts, DIE sizes, string-offset ordering, or public-type DIE offsets can invalidate accelerator entries. The file also relies on duplicated labels such as `.Ldebug_info_dwo_start*` and base labels whose relative arithmetic must remain valid after assembly.

## Test/Build Signals
This input has no standalone `RUN` line; it is assembled by an outer BOLT test. Useful validation signals are successful assembly, preserved `_Z3foov` symbol emission, and post-link debug dumps showing a DWARF5 skeleton CU, `.dwo` payload sections, `.debug_gnu_pubnames`, and `.debug_gnu_pubtypes` entries for the expected function and type names.
