# Research: sources/llvm-project/clang/test/Modules/pcm-with-errors.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/pcm-with-errors.cpp`
Purpose: verifies `-fallow-pcm-with-compiler-errors` for C++20 module interfaces, both normal and reduced BMI. Important symbols are exported `f()` and erroneous `Foo { __Int bar; }`; `main.cpp` imports the broken module but only uses the valid export. Integration role is allowing partially usable PCMs after front-end errors; study note: reduced BMI must preserve the same tolerant behavior.
