# Research: sources/llvm-project/lld/ELF/ICF.h

## Purpose

`ICF.h` declares the ELF Identical Code Folding entry point. It exposes only the templated `doIcf` function needed by the driver while keeping the folding algorithm private to `ICF.cpp`.

## Important APIs and Data Structures

- `struct Ctx` is forward declared as the owner of linker configuration, symbol tables, input sections, synthetic sections, and linker-script state.
- `template <class ELFT> void doIcf(Ctx &)` runs ICF for the selected ELF word size and endianness.

## Control Flow

After the driver has selected an `ELFT` specialization and assigned input sections to output sections, it calls `doIcf<ELFT>(ctx)` when `ctx.arg.icf` is enabled. The implementation constructs an `ICF<ELFT>` worker and runs the equivalence-class folding algorithm.

## Dependencies

The header has no includes beyond its include guard and forward declaration. Template instantiations are provided in `ICF.cpp` for `ELF32LE`, `ELF32BE`, `ELF64LE`, and `ELF64BE`, so callers only need the declaration and an available ELF type.

## Integration Points

`Driver.cpp` includes this header and calls `doIcf` after linker-script section processing. The implementation integrates with input sections, symbols, `.eh_frame`, output sections, and linker-script commands, but those details remain hidden behind the single function declaration.

## Risks

Because the header exposes a template declaration, all callers must use an ELF type that has a matching explicit instantiation in the implementation. Calling ICF too early or too late is a driver-level risk rather than a header risk: the algorithm requires output-section parent information and must run before final writing.

## Test and Build Signals

Build signals include successful resolution of all four explicit `doIcf` instantiations from the driver. Test signals include ICF being skipped when disabled and producing expected folding only after section assignment when enabled for supported ELF variants.
