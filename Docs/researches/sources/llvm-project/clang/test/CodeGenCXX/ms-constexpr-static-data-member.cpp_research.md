# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-constexpr-static-data-member.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-constexpr-static-data-member.cpp`
Purpose: verifies MSVC codegen emits constexpr static data members of array, pointer, and user-defined type forms as linkonce ODR constants. Key symbols are `S::sdm_char_array`, `S::sdm_char_ptr`, and `S::sdm_udt`. Dependencies/integration: Windows mangling and constant emission rules for inline constexpr members. Risks/study notes: good compact reference for how these distinct constexpr categories lower.
