# Research: sources/llvm-project/clang/test/Index/index-pch.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-pch.cpp`
PCH indexing regression under nondefault wchar ABI flags. It builds a PCH from declarations `const wchar_t *wideStr = L"123";` and `struct __is_void {};`, then indexes the PCH with `LIBCLANG_NOTHREADS=1`. Integration role is preserving declarations through PCH serialization while respecting `-fwchar-type=short -fno-signed-wchar`.
