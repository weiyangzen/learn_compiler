# Research: sources/llvm-project/lldb/source/Symbol/ArmUnwindInfo.cpp

## Purpose
This file implements ARM EHABI `.ARM.exidx` and `.ARM.extab` unwind information parsing. It converts compact ARM unwind bytecode into an LLDB `UnwindPlan`.

## Important APIs and Data Structures
`ArmUnwindInfo` owns extracted section data and sorted `ArmExidxEntry` records. `Prel31ToAddr` sign-extends ARM prel31 offsets. `GetByteAtOffset` reads unwind instruction bytes in EHABI significance order. `GetULEB128` decodes variable-length values. `GetUnwindPlan` parses the unwind stream and appends a row. `GetExceptionHandlingTableEntry` locates the exidx/extab entry for an address.

## Control Flow
The constructor reads exidx and extab section data, walks exidx entries two words at a time, converts function addresses via prel31, stores entries, and sorts them. `GetUnwindPlan` finds the table entry for the target address, rejects cant-unwind/personality cases it cannot handle, computes byte count and initial offset, then interprets EHABI opcodes. It tracks virtual stack pointer register and offset plus saved register offsets, then emits a CFA rule and register locations.

If the PC was not explicitly saved, the parser maps PC to LR or to LR's saved location. It marks the plan as compiler-sourced ARM exidx unwind info using DWARF register numbers.

## Dependencies
The file depends on `ARM_DWARF_Registers.h`, `Module`, `Section`, `ArmUnwindInfo`, `SymbolVendor`, `UnwindPlan`, endian utilities, LLVM sorting and bounds helpers through included headers, and section data extractors from the object file.

## Integration Points
This parser is part of the `lldbSymbol` library and feeds function unwind plans from ARM exception-handling sections. It integrates with object-file section reading and LLDB's `UnwindPlan` representation.

## Risks
Unsupported personality routines, reserved opcodes, cant-unwind entries, and malformed byte streams return false. `GetExceptionHandlingTableEntry` assumes extab offsets point inside the loaded extab data. Endianness and byte-order-within-word handling are critical for correct opcode decoding.

## Test/Build Signals
Tests should include inline exidx entries, extab-referenced entries, cant-unwind entries, vsp adjustments, integer register pops, VFP register pops, LR-to-PC fallback, big- and little-endian object data, and lookup behavior across sorted and unsorted exidx sections.
