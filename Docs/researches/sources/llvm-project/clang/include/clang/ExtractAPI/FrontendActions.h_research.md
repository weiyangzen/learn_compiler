# Research: sources/llvm-project/clang/include/clang/ExtractAPI/FrontendActions.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/FrontendActions.h`
Purpose: declares frontend actions that wire ExtractAPI collection into Clang compilation flows.

Important symbols/configuration:
- `ExtractAPIAction` derives from `ASTFrontendAction` and privately from `ExtractAPIActionBase`.
- It tracks `KnownInputFiles` and synthesizes a single include buffer in `PrepareToExecuteAction`, then emits results in `EndSourceFileAction`.
- `WrappingExtractAPIAction` derives from `WrapperFrontendAction` to run ExtractAPI alongside another action; it tracks `CreatedASTConsumer`.

Dependencies:
- Uses Clang frontend action APIs plus the shared base in `ExtractAPIActionBase.h`.

Integration role:
- `ExtractAPIAction` is the dedicated header-oriented entry point.
- `WrappingExtractAPIAction` is the side-effect mode for ordinary compilation jobs.

Risks:
- Comments note synthesized input replacement and dual end-of-file flows; lifecycle ordering bugs would be easy here.
- `WrappingExtractAPIAction` has explicit consumer-creation state, suggesting wrapper/action coordination is nontrivial.
- Several comments contain typos, but the more important point is that contract details are in comments, not visible implementation.

Study notes:
- Use this header to locate where ExtractAPI plugs into Clang frontend execution, but not to understand serialization details.
