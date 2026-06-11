# Research: sources/llvm-project/clang/test/SemaCXX/ms-iunknown-template-function.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-iunknown-template-function.cpp`
- `Purpose / integration`: Positive COM-style test showing a templated `QueryInterface` member on `IUnknown` does not break `__interface` inheritance.
- `Key points`: The file models classic COM signatures plus a templated forwarding overload using `__uuidof(Q)`; `__interface ISfFileIOPropertyPage : public IUnknown {}` should compile cleanly. Useful for the permitted template-definition exception.
