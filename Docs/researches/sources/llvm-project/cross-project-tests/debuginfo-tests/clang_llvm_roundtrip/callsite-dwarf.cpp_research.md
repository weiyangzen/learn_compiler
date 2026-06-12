# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/clang_llvm_roundtrip/callsite-dwarf.cpp

## Purpose
Checks DWARF-5 and DWARF-4 call-site metadata for a virtual call target origin.

## Important APIs/Data Structures
Defines `CBaseOne`, `CDerivedOne`, `CBaseTwo`, `CDerivedTwo::bar`, and virtual `foo` call through `DerivedOne`.

## Control Flow
The file compiles twice for x86_64 Linux, once with `-gdwarf-5` and once with `-gdwarf-4`, then dwarfdump output is checked for call-site attributes and virtual call origin handling.

## Dependencies
Depends on x86 target registration, clang, llvm-dwarfdump, and FileCheck.

## Integration Points
Verifies LLVM call target metadata survives into the appropriate standard or GNU DWARF attribute forms.

## Risks
Checks are sensitive to DWARF attribute names, register names, and tail-call lowering.

## Test/Build Signals
RUN validates `DW_AT_LLVM_virtual_call_origin` for DWARF-5 and GNU call-site forms for DWARF-4.
