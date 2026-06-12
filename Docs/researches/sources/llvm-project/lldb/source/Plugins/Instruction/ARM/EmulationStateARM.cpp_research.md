# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulationStateARM.cpp

## Purpose

This file implements a small pseudo machine state for ARM emulation tests. It stores general-purpose registers, CPSR, VFP S/D registers, and word-addressed pseudo memory, then exposes static callback functions compatible with `EmulateInstruction` register and memory access hooks.

## Important APIs/data structures

- `StorePseudoRegisterValue` and `ReadPseudoRegisterValue` map DWARF ARM register numbers to internal GPR and VFP storage.
- `ClearPseudoRegisters` and `ClearPseudoMemory` reset the in-memory test state.
- `StoreToPseudoAddress` and `ReadFromPseudoAddress` manage a `std::map<lldb::addr_t, uint32_t>` pseudo memory store.
- Static callbacks `ReadPseudoMemory`, `WritePseudoMemory`, `ReadPseudoRegister`, and `WritePseudoRegister` adapt an `EmulationStateARM` baton to LLDB emulator callbacks.
- `CompareState` checks actual versus expected registers and optionally memory, printing mismatches to an LLDB stream.
- `LoadStateFromDictionary` and `LoadRegistersStateFromDictionary` populate state from `OptionValueDictionary` data used by emulator tests.

## Control flow

Construction clears register state and initializes VFP/memory storage. Test setup typically calls `LoadStateFromDictionary`, which optionally loads a memory block from a base `address` plus a `data` array, then requires a `registers` dictionary. It loads all `r0` through `r15`, `cpsr`, and either all S registers or all D registers. The S/D exclusivity check avoids silently overwriting overlapping VFP storage.

During emulation, LLDB calls the static callback functions with a baton. Memory reads and writes support lengths up to four bytes and exactly eight bytes. Eight-byte transfers are split into two 32-bit words at `addr` and `addr + 4`. Register callbacks use the register info's DWARF number to route into the pseudo register arrays. After emulation, `CompareState` reports the first register mismatch in each category and compares memory only if the expected state contains memory.

## Dependencies

The file depends on its header, LLDB interpreter option values, register context/stack frame declarations, `RegisterValue`, `Scalar`, and `Utility/ARM_DWARF_Registers.h`. It also uses LLDB byte-order helpers and LLVM byte swapping for host-endian correction.

## Integration points

`EmulationStateARM` is a test utility for the ARM emulator rather than a production process state. It plugs into `EmulateInstruction` through callback signatures for memory and register read/write. The dictionary format is the external integration point for test data: keys include `memory`, `address`, `data`, `registers`, `rN`, `cpsr`, `sN`, and `dN`.

## Risks

Pseudo memory stores only 32-bit words and supports only transfer lengths less than or equal to four bytes or exactly eight bytes. Partial writes store a full copied 32-bit value, so byte-accurate subword memory modeling is limited. The host-byte-order handling swaps full 32-bit words but does not model target endianness independently. `ReadPseudoMemory` casts the destination pointer to `uint32_t *`, so callers must provide enough storage and tolerate alignment assumptions. The VFP overlap model is deliberate but can reject tests that mix S and D register spelling.

`CompareState` stops each register loop once a mismatch is found, which is useful for concise failures but can hide additional mismatches in the same run. Memory comparison is skipped if the expected state has no memory, so tests must explicitly include expected memory when memory writes matter.

## Test/build signals

Build success depends on ARM DWARF register constants and LLDB option-value APIs. Runtime test signals are dictionary-driven: a valid test must include all GPRs, CPSR, and exactly one complete VFP register form. Failure output from `CompareState` is the primary diagnostic signal. There are no standalone unit-test declarations in this file.
