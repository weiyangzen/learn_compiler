# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-libc-functions-inline-namespace.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-libc-functions-inline-namespace.cpp`
Purpose: checks unsafe libc-function detection when the functions live in `std` and an inline namespace `std::__1`, matching libc++-style namespacing. Important symbols are stubbed `std::copy`, `std::span`, `std::basic_string`, and C-style functions `memcpy`, `strcpy`, `snprintf`; tests distinguish unsafe direct libc calls from safe size-matched `snprintf` and benign generic algorithm calls. Integration role is name lookup/namespace handling for unsafe API classification. Study note: inline namespaces must not hide or duplicate-diagnose unsafe known functions.
