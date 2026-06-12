# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-names-static-constexpr-member.s

## Purpose
This test verifies that LLDB can find and evaluate a static constexpr class member through DWARF v5 `.debug_names`. It covers both `target variable Class::constant` and C++ expression evaluation of the same qualified name.

## Important APIs/Data Structures
The handwritten DWARF includes `.debug_info`, `.debug_abbrev`, `.debug_str`, and `.debug_names`. Important DIEs model `Class`, its static constant member, a const-qualified integer type, and the name-index entries needed for qualified lookup.

## Control Flow
`llvm-mc` builds an object. LLDB first resolves `Class::constant` as a target variable, then invokes the C++ expression parser with `expr -l c++ -- Class::constant`. Both paths must materialize the same constant value, `47`.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and LLDB's C++ type system integration for static data members and constant values. No linker step is needed.

## Integration Points
This integrates DWARF accelerator lookup, static member representation, constant extraction, and expression parser name resolution. It is a focused regression test for SymbolFileDWARF feeding Clang expression evaluation.

## Risks
Failures may come from incorrect `.debug_names` parent/qualified-name handling, static member DIE interpretation, const type construction, or expression parser lookup divergence from `target variable`.

## Test and Build Signals
Expected signals are `(const int) Class::constant = 47` for target-variable lookup and `(const int) $0 = 47` for expression evaluation.
