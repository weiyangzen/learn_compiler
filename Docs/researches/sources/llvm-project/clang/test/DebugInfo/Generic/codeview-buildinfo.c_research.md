# Research: sources/llvm-project/clang/test/DebugInfo/Generic/codeview-buildinfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/codeview-buildinfo.c`
Purpose: verifies CodeView `LF_BUILDINFO` contents, command-line embedding policy, reproducibility filtering, and source-path stripping. Important config is `clang_cl`, `/Z7`, `-gcodeview-command-line`, `-gno-codeview-command-line`, `-fdebug-compilation-dir`, and the negative checks that source filenames and `-fmessage-length` stay out of the embedded cc1 line. Integration touches driver-to-CodeView plumbing and object/PDB type records; risk is strong dependence on driver spelling and path normalization.
