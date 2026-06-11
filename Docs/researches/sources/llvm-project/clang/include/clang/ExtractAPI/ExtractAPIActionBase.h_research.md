# Research: sources/llvm-project/clang/include/clang/ExtractAPI/ExtractAPIActionBase.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/ExtractAPIActionBase.h`
Purpose: shared frontend-action state and end-of-file logic for generating ExtractAPI output.

Important symbols/configuration:
- Owns `API` (`APISet`), output stream `OS`, `ProductName`, synthesized include `Buffer`, and `IgnoresList`.
- Declares `ImplEndSourceFileAction(CompilerInstance&)` as the common completion hook.

Dependencies:
- Connects frontend execution (`CompilerInstance`) with ExtractAPI collection and ignore-list filtering.

Integration role:
- Mixed into both `ExtractAPIAction` and `WrappingExtractAPIAction` so they share output generation infrastructure.

Risks:
- This header exposes only state shape; lifecycle correctness depends on derived actions calling the base helper at the right time.
- `Buffer` ownership implies generated synthetic source is part of the action contract.

Study notes:
- Small but important coordination layer between AST visitation and serialization.
