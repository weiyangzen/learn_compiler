# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/header_exportable_declarations.hpp

## Purpose
Declares the exportable-declaration clang-tidy check and its state.

## Important APIs/Data Structures
header_exportable_declarations class, FileType enum, filename_/file_type_/extra_header_, decls_, global_decls_, skip_decls_.

## Control Flow
No executable flow except destructor declaration; state supports option-driven matching and delayed C header global export processing.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h, llvm StringRef, <fstream>, <set>, and <string>.

## Integration Points
Included by the implementation and module registration; options are consumed by clang-tidy test invocations.

## Risks
The enum names must stay synchronized with OptionEnumMapping and lit options. State semantics are sensitive to destructor timing.

## Test/Build Signals
Plugin build and clang-tidy option parsing are the signals.
