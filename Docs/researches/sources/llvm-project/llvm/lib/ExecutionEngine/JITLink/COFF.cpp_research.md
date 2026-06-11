# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFF.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFF.cpp`
Implements COFF front-door helpers for JITLink. `createLinkGraphFromCOFFObject` validates buffer kind, distinguishes plain COFF vs PE/COFF vs bigobj headers, logs the machine type, and dispatches to `createLinkGraphFromCOFFObject_x86_64`; `link_COFF` similarly dispatches by `Triple::ArchType`; `GetImageBaseSymbol` lazily resolves `__ImageBase` across external/absolute/defined namespaces. Integration role is format selection and early structural validation. Risks/study notes: only AMD64/x86_64 is supported here, parsing uses low-level header reinterpretation and bounds checks, and PE/bigobj handling is correctness-critical before deeper object parsing.
