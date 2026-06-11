# Research: sources/llvm-project/clang/test/Index/index-attrs.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-attrs.cpp`
C++ analogue of the attribute test, extending coverage to structs/classes, instance methods, and `extern "C"` functions. Important symbols are `export_s`, `import_s`, `export_gnu_s`, `import_gnu_s`, and the import/export free functions. Integration verifies attribute propagation onto member declarations and correct language classification for `extern "C"` functions; risk is target/flag sensitivity.
