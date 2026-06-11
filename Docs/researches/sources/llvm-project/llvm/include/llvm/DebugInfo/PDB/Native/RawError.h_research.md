# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawError.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawError.h`
Error-domain extension for raw PDB parsing/writing. Important pieces are the `raw_error_code` enum, `RawErrCategory()`, `make_error_code`, and `RawError` as an `ErrorInfo<..., StringError>` specialization with a dedicated `ID`. Dependencies are LLVM `Error` support and standard `is_error_code_enum`. Integration-wise this gives raw PDB code a typed, category-aware failure mechanism. Risk/study note: callers need to preserve the distinction between structured `raw_error_code`s and generic string errors.
