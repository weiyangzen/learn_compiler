# Research: sources/llvm-project/clang/test/CodeGen/windows-on-arm-dllimport-dllexport.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-on-arm-dllimport-dllexport.c`
Thumbv7 Windows test for `dllimport`/`dllexport` annotations on globals and functions, also checking `arm_aapcs_vfpcc` with hard-float. Key symbols are `export_int`, `import_int`, `export_implemented_function`, `import_function`; integration role is attribute-to-IR mapping, with ABI sensitivity to target/triple flags.
