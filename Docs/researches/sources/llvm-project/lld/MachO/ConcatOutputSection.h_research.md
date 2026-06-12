# Research: sources/llvm-project/lld/MachO/ConcatOutputSection.h

## Purpose
Declares output-section classes for concatenating Mach-O input sections and for handling text sections that may need range-extension thunks. It also defines thunk bookkeeping keys and global maps.

## Important APIs and Data Structures
`ConcatOutputSection` derives from `OutputSection` and owns `std::vector<ConcatInputSection *> inputs`, final size, file size, `addInput()`, `finalizeContents()`, `writeTo()`, and `getOrCreateForInput()`. `TextOutputSection` extends it with thunk-aware `finalize()`, `needsThunks()`, thunk access, and interleaved writing. `ThunkInfo` stores active thunk symbol/section, call counts, thunk counts, and sequence. `ThunkKey` and `ThunkMapKeyInfo` canonicalize thunk map keys by symbol plus addend, with special treatment for ICF-folded `Defined` symbols.

## Control Flow
The declarations separate ordinary concatenation from text layout. Ordinary sections assign offsets linearly during `finalizeContents()`. Text sections defer finalization to a special pass that scans branch relocations, inserts thunks, and writes inputs plus thunks in address order.

## Dependencies
Depends on `InputSection.h`, `OutputSection.h`, `Symbols.h`, LLVM `DenseMap`, `MapVector`, and common LLD helpers.

## Integration Points
Input-section gathering calls `ConcatOutputSection::getOrCreateForInput()`. `Driver.cpp`, section layout, writer code, target thunk hooks, and ICF all rely on these classes. The global `concatOutputSections` provides deterministic output-section iteration order.

## Risks
Thunk keys must include addends or branch sites to `sym` and `sym+offset` could share an invalid thunk. ICF can leave multiple symbol pointers for the same folded body; canonicalization by `(isec, value)` is required. Extern globals must be reset between links. Text and non-text sections share base APIs but have different finalization guarantees.

## Test and Build Signals
Signals include successful build and tests for section renaming, deterministic output-section order, text thunk insertion, addend-aware branch thunks, ICF interaction, and ordinary concat section size/file-size accounting.
