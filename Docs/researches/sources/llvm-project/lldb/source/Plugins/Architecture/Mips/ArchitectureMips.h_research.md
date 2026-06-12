# Research: sources/llvm-project/lldb/source/Plugins/Architecture/Mips/ArchitectureMips.h

## Purpose
Declares the MIPS architecture plugin interface for LLDB.

## Important APIs and Data Structures
`ArchitectureMips` derives from `Architecture`. It declares plugin registration/naming, no-op `OverrideStopInfo`, `GetBreakableLoadAddress`, callable/opcode load-address conversion, `IsValidTrapInstruction`, and private `GetInstructionAtAddress`. It stores the selected `ArchSpec` as `m_arch`.

## Control flow
The implementation's factory constructs `ArchitectureMips` for MIPS targets and saves the architecture flags. LLDB then calls the declared overrides for breakpoint placement, address normalization, and trap validation.

## Dependencies
Includes `lldb/Core/Architecture.h` and `lldb/Utility/ArchSpec.h`. Method signatures depend on `Target`, `Address`, `Instruction`, `AddressClass`, and LLVM byte arrays.

## Integration points
The header is consumed by `ArchitectureMips.cpp` and the plugin registry. It connects MIPS-specific delay-slot logic with generic target breakpoint code.

## Risks
Because `m_arch` is captured at construction, later target architecture mutations could leave the plugin with stale ISA flags. Private instruction lookup depends on disassembler behavior and target memory availability.

## Test/Build Signals
Compilation validates interface conformance. Functional signals include MIPS plugin selection, breakable address adjustment near delay slots, and MIPS trap validation.
