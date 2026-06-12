# Research: sources/llvm-project/lld/ELF/Thunks.h

## Purpose

`Thunks.h` declares the ELF thunk interface used by LLD. Thunks are linker-generated code sequences that redirect relocations through intermediate code when direct calls or branches cannot satisfy architecture, ABI, range, state, or security constraints. The header exposes the base `Thunk` class, thunk factory functions, landing-pad support, and PPC helper writers.

## Important APIs/data structures

`class Thunk` is the central abstraction. It stores `Ctx &ctx`, destination `Symbol &destination`, relocation `addend`, optional `landingPad`, synthetic symbols in `syms`, current `offset`, and `alignment`. Required virtual methods are `size()`, `writeTo(uint8_t *)`, and `addSymbols(ThunkSection &)`. Optional virtual methods include `getTargetInputSection`, `isCompatibleWith`, and `needsSyntheticLandingPad`.

`getThunkTargetSym()` returns `syms[0]`, the primary symbol used as a relocation target. `setOffset` updates all owned symbol values when the thunk moves. `addSymbol` creates a synthetic local symbol inside the thunk section.

The public factories are `addThunk(Ctx &, const InputSection &, Relocation &)` and `addLandingPadThunk(Ctx &, Symbol &, int64_t)`. The helper writers `writePPC32PltCallStub` and `writePPC64LoadAndBranch` expose reusable PPC instruction sequences.

## Control flow

Relocation processing or thunk creation identifies a relocation that needs indirection and calls `addThunk`. The returned `Thunk` is inserted into a `ThunkSection`, which invokes `addSymbols` so the original relocation can be retargeted at the thunk's primary symbol. During layout, `ThunkSection::assignOffsets` calls `setOffset` as thunk placement changes. During output writing, `ThunkSection::writeTo` calls each thunk's `writeTo` implementation.

Compatibility flows through `isCompatibleWith`: thunk sections and creators can reuse existing thunks only when the caller input section and relocation match the thunk's constraints. Some thunks override `getTargetInputSection` to force placement immediately before the target. AArch64-style indirect-branch restrictions can use `needsSyntheticLandingPad` and `landingPad` to route an indirect branch to a nearby safe direct-branch target.

## Dependencies

The header depends on LLVM `SmallVector` and LLD `Relocations.h`. It forward-declares `Ctx`, `Defined`, `InputFile`, `Symbol`, `InputSection`, and `ThunkSection`. Implementations in `Thunks.cpp` depend on target relocation encoders, synthetic local symbol creation, architecture flags, and output-section layout.

## Integration points

`ThunkSection` in `SyntheticSections.h` owns `Thunk` objects and provides the section context for generated symbols and bytes. `Writer.cpp` drives thunk creation through `ThunkCreator` during address-dependent layout. `TargetInfo::needsThunk` and architecture-specific branch-range logic determine when factories are called. Symbol and relocation code uses `getThunkTargetSym` to redirect original relocations to generated code.

## Risks

The header's contract assumes every thunk defines at least one symbol before `getThunkTargetSym` is used. Offset updates must remain consistent with all synthetic symbols. Reuse through `isCompatibleWith` is safe only if subclasses accurately encode their caller-specific constraints. Placement-sensitive thunks must correctly override `getTargetInputSection`; otherwise generated code may be out of range or semantically wrong. Landing-pad handling requires coordination between thunk generation and target-specific security rules.

## Test/build signals

Build signals include correct inclusion from ELF writer, synthetic-section, and target code without circular-definition issues. Behavioral tests should show relocations redirected to thunk symbols, repeated offset assignment updating symbol values, safe thunk reuse, target-input-section placement for MIPS-like thunks, AArch64 landing-pad creation where needed, and PPC helper sequences used consistently by PPC thunk implementations.
