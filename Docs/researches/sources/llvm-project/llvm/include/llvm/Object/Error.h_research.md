# Research: sources/llvm-project/llvm/include/llvm/Object/Error.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/Error.h`
- Purpose: object-library-specific error taxonomy and base error classes for malformed binaries.
- Important symbols: `object_error` enumerates core parse/lookup failures; `make_error_code` bridges to `std::error_code`; `BinaryError` is the common superclass for malformed-binary errors; `GenericBinaryError` packages human-readable parse failures; `createError` is a convenience constructor.
- Dependencies: `llvm/Support/Error.h` and standard `<system_error>`.
- Integration role: common failure plumbing for all object-format readers in this subset; callers can distinguish parse problems from other LLVM errors.
- Risks: `createError` always maps to `parse_failed`, which may collapse more precise semantics unless callers use specific subclasses/codes; `BinaryError` still inherits `ECError` for compatibility, noted as temporary.
- Study notes: when auditing parser code, look for whether it returns `GenericBinaryError`, `createError`, raw `object_error`, or fatal assertions; that tells you how recoverable malformed input is.
