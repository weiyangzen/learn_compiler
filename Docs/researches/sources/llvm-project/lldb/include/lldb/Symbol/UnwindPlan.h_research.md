# Research: sources/llvm-project/lldb/include/lldb/Symbol/UnwindPlan.h

## Purpose
`UnwindPlan.h` declares LLDB's canonical representation of how to unwind out of a function. It describes frame address computation and saved-register recovery over instruction ranges, normalizing information from DWARF CFI, compact unwind, architecture defaults, or assembly prologue analysis.

## Important APIs and Data Structures
`UnwindPlan` contains a vector of `Row`, optional valid address ranges, register numbering kind, return-address register, source name, and `LazyBool` flags for compiler source, validity at all instructions, and signal-trap behavior.

`Row::AbstractRegisterLocation` describes where a register value is restored from: unspecified, undefined, same, CFA/AFA offset, other register, DWARF expression, or constant. `Row::FAValue` describes how to compute CFA/AFA: register plus offset, dereferenced register, DWARF expression, return-address search, or constant. `Row` stores an instruction offset, CFA/AFA values, register locations, and a flag making unspecified registers undefined.

## Control Flow
Unwind producers append or insert rows ordered by function offset. Each row states how the frame address and saved registers are known at that offset. The unwinder asks `GetRowForFunctionOffset` for the best row at a PC, translates register numbers according to `m_register_kind`, and uses row register locations to reconstruct caller registers. Plans can restrict valid address ranges and mark special semantics such as signal frames or compiler-emitted reliability.

## Dependencies
The header depends on address ranges, `ConstString`, streams, LLDB private declarations, and standard map/memory/vector containers.

## Integration Points
`UnwindPlan` is produced by `CallFrameInfo`, `CompactUnwindInfo`, `ArmUnwindInfo`, assembly emulation, and `SymbolFile::GetUnwindPlan`; cached and selected through `UnwindTable`/`FuncUnwinders`; and consumed by stack unwinding and register recovery.

## Risks
DWARF expression pointers are not copied and must have module lifetime. Incorrect register kind or return-address register makes plans unusable across architecture layers. `UnspecifiedRegistersAreUndefined` changes fallback behavior and can prevent using newer-frame register values. Validity-at-all-instructions flags affect stepping/unwinding inside prologues. Row insertion/replacement must preserve sorted offsets.

## Test/Build Signals
Tests should cover row insertion/replacement, row lookup by function offset including unknown start, all register location kinds, CFA/AFA expressions, signal-trap and compiler-source flags, valid address ranges, dump output, register info translation, and lifetime assumptions for DWARF expression bytes.
