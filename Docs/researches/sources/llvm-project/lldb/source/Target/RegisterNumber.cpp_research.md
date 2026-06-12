# Research: sources/llvm-project/lldb/source/Target/RegisterNumber.cpp

## Purpose
`RegisterNumber.cpp` implements a small helper that represents a register number in one numbering scheme and lazily converts it to other LLDB register kinds. It caches conversions and stores a display name from the owning thread's register context.

## Important APIs and Data Structures
- `RegisterNumber(Thread &, RegisterKind, uint32_t)` captures the thread register context, original kind, original number, and best-effort register name.
- `init` reinitializes an existing object with thread/kind/number.
- `m_kind_regnum_map` caches conversions from requested `RegisterKind` to register number.
- `GetAsKind` returns the original number for the original kind or calls `RegisterContext::ConvertBetweenRegisterKinds`.
- `operator==` compares registers even when the two operands use different numbering schemes.
- `IsValid`, `GetRegisterNumber`, `GetRegisterKind`, and `GetName` expose state.

## Control Flow
Construction and `init` ask the thread for its register context, convert the input register to LLDB numbering, and record the corresponding `RegisterInfo::name` when available. `GetAsKind` returns invalid for invalid source numbers, checks the cache, delegates conversion to the register context, caches successful non-invalid conversions, and returns the result. Equality first checks validity parity, then either compares same-kind values directly or converts each side into the other's kind.

## Dependencies
- `Thread` supplies the current `RegisterContext`.
- `RegisterContext` performs conversion between register numbering schemes and supplies `RegisterInfo`.
- LLDB register-kind constants and `LLDB_INVALID_REGNUM` define validity.

## Integration Points
- Unwind code uses `RegisterNumber` to bridge LLDB, generic, DWARF, EH frame, and architecture-specific numbering.
- Debug logging can use `GetName` for human-readable register names.
- Any code comparing register identities across numbering schemes can use the equality operator.

## Risks
- The default constructor does not initialize all scalar members in this file; correctness depends on header defaults or later `init`.
- Cached conversions can become stale if the underlying register context changes, though register numbering is normally stable per thread/process.
- `GetName` returns `m_name`'s internal C string; object lifetime must outlive use.
- Equality takes non-const references, limiting use with const objects.

## Test/Build Signals
- Tests should cover construction with valid/invalid contexts, conversion caching, cross-kind equality, invalid register behavior, and name lookup.
- Unwind tests indirectly exercise conversions across generic and LLDB numbering.
- Static analysis can flag default-initialization assumptions and non-const comparison operators.
