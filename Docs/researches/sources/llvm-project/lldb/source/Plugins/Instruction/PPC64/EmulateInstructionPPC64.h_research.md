# Research: sources/llvm-project/lldb/source/Plugins/Instruction/PPC64/EmulateInstructionPPC64.h

## Purpose
This header declares the LLDB PPC64 instruction emulator plugin.

## Important APIs/data structures
`EmulateInstructionPPC64` derives from `EmulateInstruction` and exposes plugin lifecycle, instance creation, architecture support, instruction read/evaluation, register lookup, and function-entry unwind generation. The private `Opcode` structure describes mask/value instruction matching and callback dispatch. The private `m_fp` field tracks whether frame-pointer setup has already been observed.

## Control flow
LLDB creates the plugin via `CreateInstance` for supported PPC64 architectures. The implementation reads an opcode, matches it against private `Opcode` entries, and dispatches to callbacks declared in this header.

## Dependencies
The header includes LLDB emulation, option-value, and logging interfaces plus `<optional>`. The implementation supplies the PPC64LE register table and bit decoding helpers.

## Integration points
The class advertises support for `eInstructionTypeAny` and `eInstructionTypePrologueEpilogue`, but not general PC-modifying emulation. `GetRegisterInfo` and `CreateFunctionEntryUnwind` connect this plugin to LLDB's unwind engine.

## Risks
The callback list is intentionally small, so unsupported prologue patterns will fail. `m_fp` is single-state tracking, which is adequate for a linear prologue scan but not a full PPC64 execution model.

## Test/build signals
Compilation verifies the declared callbacks and base-class overrides. Runtime signals should include plugin selection for PPC64 triples, support-type filtering, and correct unwind metadata for PPC64 ABI frame setup.
