# Research: sources/llvm-project/lld/ELF/Thunks.cpp

## Purpose

`Thunks.cpp` implements ELF thunk subclasses and architecture dispatch for creating them. A thunk is linker-generated code placed between a relocation site and its target to extend branch range, switch instruction state, call through PLT/GOT stubs, satisfy ABI register requirements, or provide AArch64 BTI landing pads. The file supports AArch64, ARM/Thumb, AVR, Hexagon, MIPS/microMIPS, PPC32, and PPC64.

## Important APIs/data structures

The base `Thunk` implementation defines the constructor, destructor, `addSymbol`, and `setOffset`. Concrete subclasses implement `size`, `writeTo`, `addSymbols`, and sometimes `isCompatibleWith`, `getTargetInputSection`, or `needsSyntheticLandingPad`.

AArch64 classes include `AArch64Thunk`, `AArch64ABSLongThunk`, `AArch64ABSXOLongThunk`, `AArch64ADRPThunk`, and `AArch64BTILandingPadThunk`. ARM/Thumb classes include `ARMThunk`, `ThumbThunk`, v7 absolute/PI thunks, v6-M execute-only and PI thunks, v5 LDR PC thunks, and v4 state-switching thunks. Other families include `AVRThunk`, `HexagonThunk`, `MipsThunk`, `MicroMipsThunk`, `MicroMipsR6Thunk`, `PPC32PltCallStub`, `PPC32LongThunk`, `PPC64PltCallStub`, `PPC64R2SaveStub`, `PPC64R12SetupStub`, `PPC64PILongBranchThunk`, and `PPC64PDLongBranchThunk`.

Public helpers are `addThunk(Ctx &, const InputSection &, Relocation &)`, `addLandingPadThunk(Ctx &, Symbol &, int64_t)`, `writePPC32PltCallStub`, and `writePPC64LoadAndBranch`.

## Control flow

Thunk creation enters through `elf::addThunk`, which switches on `ctx.arg.emachine` and delegates to architecture-specific factories. AArch64 selects ADRP, absolute, or execute-only long thunks based on `picThunk` and pure-code section flags, and may require BTI landing pads. ARM creation first accounts for architecture capabilities (`armHasMovtMovw`, `armJ1J2BranchEncoding`, `armHasBlx`), then chooses ARM or Thumb, absolute or position-independent, and execute-only-compatible sequences. PPC factories distinguish PLT calls, TOC-save/setup requirements, NOTOC calls, and long-branch table use.

At write time, each thunk writes fixed instruction templates and applies target relocations with `ctx.target->relocateNoSym`. Several base classes first test whether a short direct branch is still possible. Once a thunk has needed a long form, it avoids reverting to short form to prevent layout oscillation. `addSymbols` creates synthetic local symbols that relocations can target and, for ARM/AArch64, mapping symbols marking code/data regions.

## Dependencies

The file includes `Thunks.h`, `Config.h`, `InputFiles.h`, `InputSection.h`, `OutputSections.h`, `Symbols.h`, `SyntheticSections.h`, and `Target.h`. It depends on target helpers such as `write16/write32`, `getAArch64Page`, `isAArch64BTILandingPad`, `getPPC64TocBase`, `getPPC64GlobalEntryToLocalEntryOffset`, `writePrefixedInst`, MIPS mode predicates, and PPC instruction constants visible through included headers.

## Integration points

`Writer.cpp` owns `ThunkCreator` and calls it during address-dependent layout when `ctx.target->needsThunks` is set. `ThunkSection` from `SyntheticSections.h` stores and writes these thunks. `TargetInfo::needsThunk` and branch-range hooks decide when thunks are required. `Symbols.h` provides destination symbols, PLT/GOT virtual addresses, and attributes such as `stOther`. PPC64 long-branch thunks integrate with `PPC64LongBranchTargetSection` and `.rela.dyn` for position-independent tables.

## Risks

Instruction encodings, offsets, and relocation types are architecture-critical and easy to get subtly wrong. Short-vs-long thunk decisions affect layout convergence; reverting from long to short can oscillate, so the code deliberately latches long-form decisions. Compatibility checks must prevent reusing stubs across incompatible caller state, input files, addends, or relocation forms. Execute-only code cannot use literal pools, requiring different sequences. AArch64 BTI thunks must land only on valid BTI-compatible targets. PPC64 TOC and NOTOC stubs must preserve ABI register requirements. MIPS LA25 thunks must be adjacent to the correct target input section when required.

## Test/build signals

Useful signals include ELF LLD tests for branch-range extension, ARM/Thumb interworking across architecture levels, execute-only thunk generation, AArch64 BTI and pure-code thunks, AVR out-of-range GS relocations, Hexagon branch thunks, MIPS and microMIPS LA25 thunks, PPC32 PLT stubs, PPC64 PLT/TOC/NOTOC/long-branch stubs, PIC vs non-PIC thunks, thunk symbol naming/mapping symbols, and convergence of layout with repeated address assignment.
