# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFCFIPrinter.cpp

Source group: `group-006322-b0d3227dbd7e`
Grouped report: `Docs/researches/groups/group-006322-b0d3227dbd7e_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFCFIPrinter.cpp`

- Purpose: renders decoded call frame instruction programs (`CFIProgram`) in human-readable form.
- Important symbols:
  - `printRegister()` maps DWARF register numbers through `DIDumpOptions::GetNameForDWARFReg`, else prints `regN`.
  - `printOperand()` formats operand types from `CFIProgram::OperandType`, including address advancement, factored offsets, address spaces, and embedded DWARF expressions.
  - `dwarf::printCFIProgram()` iterates instructions and prints opcode names plus decoded operands.
- Dependencies/configuration:
  - Depends on `DWARFCFIProgram` operand metadata, `DWARFExpressionPrinter`, and `DIDumpOptions`.
  - Uses optional running `Address` state so `OT_FactoredCodeOffset` can show absolute target addresses as instructions advance.
- Integration role:
  - Used by frame dump code (`DWARFDebugFrame.cpp`) to display CIE/FDE instruction streams.
- Risks:
  - Output quality depends on operand-type tables in `CFIProgram`; unsupported combinations fall back to generic “Unsupported operand”.
  - Signedness handling is intentionally non-obvious for legacy DWARF offsets.
- Study notes:
  - This file is presentation-only; semantic decoding of rows happens elsewhere (`parseRows`, unwind table code).
