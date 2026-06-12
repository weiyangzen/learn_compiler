# Research: sources/llvm-project/lldb/tools/debugserver/source/ARM_DWARF_Registers.h

## Purpose

`ARM_DWARF_Registers.h` defines DWARF register-number constants for 32-bit ARM as used by debugserver register metadata and unwind/debug information mapping.

## Important APIs and Data Structures

- The anonymous enum maps core registers `dwarf_r0` through `dwarf_cpsr` starting at 0.
- Floating/vector ranges include VFP `dwarf_s0` at 64, FPA `dwarf_f0` at 96, VFP/Neon `dwarf_d0` at 256, and Neon quad registers `dwarf_q0` at 288.
- Wireless MMX and XScale accumulator ranges include overlapping aliases at 104 and data/control ranges at 112 and 192.
- Banked and saved program status registers start at `dwarf_spsr = 128` and `dwarf_r8_usr = 144`.

## Control Flow

There is no executable control flow. Including the header makes the enum constants available to register tables and architecture code.

## Dependencies

The file has only include-guard dependencies and no external includes. Its values depend on the ARM DWARF register numbering convention expected by LLDB/debugserver.

## Integration Points

Architecture-specific register descriptions use these constants in `DNBRegisterInfo::reg_dwarf` fields so debugserver can report correct DWARF register numbers over LLDB/gdb-remote interfaces.

## Risks

These numeric values are ABI contracts. Changing them would corrupt register-to-DWARF mapping and unwind behavior. The overlapping Wireless MMX/XScale aliases are intentional and must be preserved by consumers.

## Test and Build Signals

Signals include successful compilation of ARM register tables and correct register metadata in remote protocol responses. Unwinding and register-name tests on ARM targets are the behavioral checks for these constants.
