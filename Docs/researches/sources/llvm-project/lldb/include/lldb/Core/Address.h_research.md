# Research: sources/llvm-project/lldb/include/lldb/Core/Address.h

## Purpose
Declares LLDB's section-plus-offset address value type. It models both file addresses and runtime load addresses through sections that can slide as modules are loaded or unloaded.

## Important APIs/Data Structures
`Address` stores a weak section pointer and offset. Important APIs include construction from section/offset, file address, or absolute address; comparison helpers for file/load/module-offset order; multiple dump styles; file/load/callable/opcode load address conversion; validity and section-offset checks; file-section and load-address resolution; module/section access; offset/raw/slide mutation; symbol-context calculation; and deleted-section detection. `ModulePointerAndOffsetLessThanFunctionObject` supports ordered maps keyed by address.

## Control Flow
Debug info and object files produce section-offset addresses. Runtime loaders resolve sections to load addresses in a `Target`; callers convert addresses to callable or opcode forms via architecture/target policy before setting PCs or writing breakpoints.

## Dependencies
Depends on LLDB section/module/target/symbol abstractions, `Stream`, address/class enums, and `llvm::StringRef`. It deliberately uses a weak section pointer so addresses do not keep sections/modules alive.

## Integration Points
Used throughout breakpoint resolution, line tables, symbols, disassembly, memory access, and `AddressRange`. Breakpoint locations store `Address` values and maps use the module-pointer-plus-offset comparator for uniqueness.

## Risks
Comparisons across different modules are only partially meaningful. Weak section references can expire after module unload, requiring `SectionWasDeleted` handling. Confusing callable and opcode load addresses can set breakpoints or PCs at architecture-invalid addresses.

## Test/Build Signals
Address conversion tests, module load/unload tests, breakpoint address tests, symbol-context lookup tests, and architecture-specific ARM/Thumb address tests are key signals.
