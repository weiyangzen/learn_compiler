# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulationStateARM.h

## Purpose

This header declares `EmulationStateARM`, a pseudo register and memory backing store used to test ARM instruction emulation without a live process. It provides direct state manipulation methods plus static callback adapters that match `EmulateInstruction` read/write callback signatures.

## Important APIs/data structures

- `m_gpr[17]` stores ARM general registers plus CPSR using DWARF register numbering offsets.
- `m_vfp_regs` stores `s_regs[32]` and `d_regs[16]`; D0-D15 overlap the S register array while D16-D31 use separate 64-bit storage.
- `m_memory` maps pseudo addresses to 32-bit values.
- Public state methods cover storing/reading pseudo registers, storing/reading pseudo addresses, clearing state, loading from a dictionary, and comparing against another pseudo state.
- Static callbacks expose pseudo memory and pseudo registers through `EmulateInstruction` callback signatures.
- Copy construction and assignment are deleted to keep pseudo state ownership explicit.

## Control flow

The header's intended flow is: create a state object, load or manually populate registers/memory, install static callbacks with the object as baton, run an `EmulateInstruction` test, then compare actual and expected state. Callback users do not access the arrays directly; they pass through `RegisterInfo` or memory addresses and the static functions forward into instance methods.

## Dependencies

The header depends on `<map>`, `lldb/Core/EmulateInstruction.h`, and `lldb/Core/Opcode.h`. It exposes `lldb_private::OptionValueDictionary`, `lldb_private::Stream`, `lldb_private::RegisterInfo`, `lldb_private::RegisterValue`, and LLDB address types through method signatures.

## Integration points

The main integration point is LLDB's emulator test harness. `ReadPseudoMemory`, `WritePseudoMemory`, `ReadPseudoRegister`, and `WritePseudoRegister` are shaped so an `EmulateInstruction` instance can treat an `EmulationStateARM` object as its backing process. `LoadStateFromDictionary` connects this state to test data described as LLDB option dictionaries.

## Risks

The memory model is intentionally simple and word-oriented, so it is not a full process memory abstraction. The register arrays assume DWARF register constants form compatible ranges; changes in ARM register numbering would require changes in the implementation. The class is not copyable and not documented as thread-safe. Because the header does not expose target endianness or byte-level memory buffers, tests involving subword memory effects need careful validation.

## Test/build signals

The header builds when LLDB core types are available. Meaningful test signals come from users of this class: successful dictionary loading, emulator callbacks returning nonzero read/write lengths, and `CompareState` reporting no differences. The class itself declares no direct test runner.
