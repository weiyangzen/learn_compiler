# Research: sources/llvm-project/libunwind/src/dwarf2.h

## Purpose

`dwarf2.h` defines the DWARF call-frame, exception-header pointer encoding, and expression opcode constants used by libunwind's DWARF parser. It is a compact internal copy of standardized numeric values needed when interpreting `.eh_frame` and CFI programs.

## Important APIs and Data Structures

The file contains anonymous enum constants for `DW_CFA_*` instructions, GNU and AArch64 CFI extensions, `DW_EH_PE_*` pointer encodings, and `DW_OP_*` expression opcodes. Notable values include `DW_CFA_def_cfa`, `DW_CFA_expression`, `DW_CFA_remember_state`, `DW_EH_PE_pcrel`, `DW_EH_PE_indirect`, and register/base-register expression opcodes.

## Control Flow

There is no runtime control flow in this header. Its values are consumed by parser switch statements elsewhere to decode instruction streams and expressions.

## Dependencies

The header is standalone aside from include guards. Its semantic dependency is the DWARF and Itanium exception-handling encoding specifications, plus GNU/AArch64 extension assignments used by compiler-generated CFI.

## Integration Points

DWARF parsing code such as `DwarfParser.hpp`, `DwarfInstructions.hpp`, and EH-frame lookup code uses these constants to interpret unwind metadata. Tests with custom CFI escapes, remembered-state directives, and bad unwind info depend on these values being correct.

## Risks

Changing a numeric value breaks binary compatibility with compiler-emitted unwind data. Some opcodes share values in different extension namespaces, such as GNU and AArch64 definitions, so parser context matters. Missing newer opcodes can make valid unwind info fail.

## Test and Build Signals

Build signal is broad inclusion by DWARF-enabled targets. Runtime signals include DWARF unwind tests, `remember_state_leak.pass.sh.s`, `aarch64_vg_unwind.pass.cpp`, `floatregister.pass.cpp`, and tests that force linear `.eh_frame` FDE search.
