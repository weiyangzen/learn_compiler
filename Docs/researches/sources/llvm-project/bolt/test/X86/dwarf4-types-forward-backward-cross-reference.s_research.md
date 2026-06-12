# Research: sources/llvm-project/bolt/test/X86/dwarf4-types-forward-backward-cross-reference.s

## Purpose

This test verifies that BOLT handles forward and backward cross-CU type references in DWARF4 input that uses `-fdebug-types-section` style type units.

## Important APIs/Data Structures

- `.debug_types` COMDAT sections contain multiple `DW_TAG_type_unit` records with type signatures and type DIE offsets.
- `DW_AT_type [DW_FORM_ref_addr]` is used for cross-unit references rather than CU-relative references.
- Manually modified labels such as cross-reference targets encode forward and backward references among `Foo`, `Foo2a`, and `Foo3a` style types.
- `llvm-bolt --update-debug-sections` rewrites the debug sections, and `llvm-dwarfdump --debug-info` validates final references.

## Control Flow

The assembly combines functions from conceptual `main.cpp`, `helper.cpp`, and `helper1.cpp`, then emits several type units and compile-unit DIEs. Some variable type references are manually modified to point to type DIEs in other units, both earlier and later in the final debug layout. The RUN pipeline assembles, links, runs BOLT, and checks that post-BOLT `DW_FORM_ref_addr` attributes resolve to the intended named types across unit boundaries.

## Dependencies

The test depends on Linux, DWARF4 type units in `.debug_types`, COMDAT section semantics, absolute reference-address forms, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's cross-unit reference tracking and type-unit preservation. It covers the path that updates absolute DIE references after BOLT has potentially reordered, regenerated, or emitted debug sections.

## Risks

Cross-CU references are offset-fragile and can silently resolve to the wrong DIE if unit layout accounting is wrong. Forward references stress lookup before target emission, while backward references stress remapping of already-seen units. Changes to type-unit emission or `llvm-dwarfdump` name rendering can affect the hard-coded expected offsets and names.

## Test/Build Signals

The post-BOLT dump must show DWARF4 variables whose `DW_AT_type [DW_FORM_ref_addr]` values resolve to `Foo2a`, `Foo`, and `Foo3a` at the checked absolute debug-info offsets.
