# Research: sources/llvm-project/llvm/include/llvm/Support/VirtualOutputError.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/VirtualOutputError.h`
Purpose: error types for the virtual output subsystem. Important symbols are `OutputErrorCode`, `output_category()`, `make_error_code`, and three `ErrorInfo` subclasses: `OutputError`, `OutputConfigError`, and `TempFileOutputError`, plus helper converters from `std::error_code`. Dependencies are LLVM `Error` support and `VirtualOutputConfig`. Integration role: richer diagnostics carrying output path, temp path, and invalid config state through LLVM’s typed error system. Risks/study notes: codes like `not_closed`, `already_closed`, and `has_open_proxy` expose lifecycle invariants that callers of `OutputFile` must respect.
