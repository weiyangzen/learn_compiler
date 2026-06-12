# Research: sources/llvm-project/lld/ELF/Arch/AMDGPU.cpp

## Purpose
This file implements lld's ELF target support for AMDGPU. It focuses on AMDGPU e_flags compatibility rules across ABI versions, dynamic relocation selection, relocation expression classification, relocation writing, and implicit addend extraction.

## Important APIs and Data Structures
- `AMDGPU : TargetInfo` is the target implementation. Its constructor sets `relativeRel`, `gotRel`, and `symbolicRel` to AMDGPU relocation kinds.
- `calcEFlags()` dispatches e_flags merging based on `EI_ABIVERSION`.
- `calcEFlagsV3()` requires identical e_flags across all objects for HSA v2/v3.
- `calcEFlagsV4()` merges machine, XNACK, and SRAM ECC feature categories for HSA v4/v5 using AMDGPU ANY/ON/OFF/UNSUPPORTED rules.
- `calcEFlagsV6()` extends v4 handling with generic-version compatibility.
- `getRelExpr()` maps supported relocation types to `R_ABS`, `R_PC`, or `R_GOT_PC`.
- `relocate()` writes 16-, 32-, or 64-bit relocation results, including the scaled `R_AMDGPU_REL16` branch value.
- `getDynRel()` allows only `R_AMDGPU_ABS64` as a dynamic relocation.
- `getImplicitAddend()` reads addends for `R_AMDGPU_ABS64` and `R_AMDGPU_RELATIVE64`.

## Control Flow
Target setup calls `setAMDGPUTargetInfo()` and installs `AMDGPU`.

When calculating output e_flags, `calcEFlags()` returns 0 for no objects, reads the first object's ABI version, and routes to the version-specific merge function. Each merge routine iterates remaining object files, reports incompatibilities, and returns the merged flags or 0 on failure.

Relocation scanning uses `getRelExpr()` for known relocations. During writing, `relocate()` switches on the relocation type and writes the appropriate low or high half of the value. `R_AMDGPU_REL16` converts byte displacement to a signed instruction-scaled value by `(val - 4) / 4` before range checking.

## Dependencies
The file depends on lld ELF `InputFile`, `ObjFile<ELF64LE>`, symbols, target abstractions, error handling, LLVM ELF AMDGPU constants, and endian writers/readers.

It assumes AMDGPU ELF inputs are 64-bit little-endian object files for e_flags extraction.

## Integration Points
- `setAMDGPUTargetInfo()` registers the target in `ctx.target`.
- e_flags calculation integrates with final ELF header emission and compatibility diagnostics.
- Dynamic relocation choices integrate with `.rela.dyn` generation for AMDGPU.
- `getRelExpr()`, `relocate()`, and `getImplicitAddend()` are called by generic lld relocation scanning and writing paths.

## Risks
- ABI-version-specific e_flags rules are easy to regress when AMDGPU ABI definitions evolve.
- The feature merging logic for ANY versus explicit ON/OFF/UNSUPPORTED is asymmetric and depends on the first object as the initial state.
- Unsupported relocation types produce diagnostics in scanning but are unreachable in writing; mismatches between scan support and writer support would become internal errors.
- `R_AMDGPU_REL16` scaling assumes the relocation value convention used by the target backend.

## Test/Build Signals
- Tests should link object files with compatible and incompatible AMDGPU machine, XNACK, SRAM ECC, generic-version, and ABI-version flags.
- Relocation tests should cover ABS32/ABS64, REL32/REL64, GOTPCREL low/high, and REL16 range checking.
- Build signals are successful compilation with AMDGPU ELF constants and lld target registration.
