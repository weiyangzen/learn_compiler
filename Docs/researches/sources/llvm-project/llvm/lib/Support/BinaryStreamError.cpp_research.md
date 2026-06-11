# Research: sources/llvm-project/llvm/lib/Support/BinaryStreamError.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BinaryStreamError.cpp`
- Purpose: defines `BinaryStreamError`, LLVM’s typed error for stream/buffer read/write failures.
- Important symbols/config: constructors from `stream_error_code` and/or context string; `log`, `getErrorMessage`, `convertToErrorCode`; static RTTI-style `ID`.
- Dependencies: `ErrorInfo`-style LLVM error infrastructure and `raw_ostream`.
- Integration role: shared error type used by binary stream readers/writers/ref wrappers.
- Risks: `convertToErrorCode()` always returns `inconvertibleErrorCode()`, so callers must propagate or stringify the rich error rather than expect a stable `std::error_code`.
- Study notes: messages are eagerly formatted in constructors, including optional appended context.
