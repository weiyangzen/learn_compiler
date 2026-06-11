# Research: sources/llvm-project/clang/lib/CodeGen/CGRecordLayoutBuilder.cpp

Source group: `group-004885-e7a8fc7aea15`
Grouped report: `Docs/researches/groups/group-004885-e7a8fc7aea15_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGRecordLayoutBuilder.cpp`
- Purpose: implements AST-record-layout to LLVM-record-layout lowering, including nontrivial ABI rules for unions, bitfields, bases, virtual bases, padding, packing, and zero-initializability.
- Important symbols and flow:
  - `CGRecordLowering`: builder state machine used by `CodeGenTypes::ComputeRecordLayout`.
  - `MemberInfo`: internal sorted item representing storage-bearing members (`Field`, `Base`, `VBase`, `VFPtr`, `VBPtr`) or synthetic storage/padding.
  - `lower(bool NVBaseType)`: orchestrates the pipeline: collect members, clip bitfield storage, add capstone, determine packedness, insert padding, compute zero-init, fill output maps, compute AAPCS volatile bitfield alternatives.
  - `accumulateBitFields(...)`: major ABI-sensitive routine with two paths:
    - Microsoft/ms_struct path uses discrete storage units by formal type.
    - SysV/Itanium-style path builds “access units” with heuristics around register size, alignment, barriers, tail padding, and `FineGrainedBitfieldAccesses`.
  - `computeVolatileBitfields()`: rewrites volatile access parameters for AAPCS when `AAPCSBitfieldWidth` is enabled and safe.
  - `calculateTailClippingOffset(...)` / `checkBitfieldClipping(...)`: enforce that bitfield storage does not overlap later storage or unusable tail padding.
  - `determinePacked()` / `insertPadding()` / `fillOutputFields()`: finalize LLVM field list and source-to-LLVM mappings.
  - `CodeGenTypes::ComputeRecordLayout(...)`: constructs complete and possibly base-subobject `llvm::StructType`s, transfers builder maps into `CGRecordLayout`, and runs debug-only consistency checks against `ASTRecordLayout`.
- Dependencies/configuration:
  - Depends heavily on `ASTRecordLayout`, `ASTContext`, `DataLayout`, `CodeGenOptions`, ABI helpers, and C++ inheritance metadata.
  - Target/ABI switches materially affect behavior:
    - Microsoft ABI or `ms_struct` changes bitfield coalescing.
    - AAPCS + `AAPCSBitfieldWidth` changes volatile access containers.
    - Big-endian targets reverse bit offsets.
    - `FineGrainedBitfieldAccesses` prevents access-unit merging.
    - Overlapping virtual-base behavior is disabled for Microsoft ABI.
- Integration role:
  - This file is the source of truth for how Clang CodeGen maps source record layout decisions into LLVM struct bodies plus side maps used later for field emission.
  - `CGRecordLayout` instances built here are consumed throughout CodeGen for field GEPs, base access, zero initialization, and bitfield load/store synthesis.
- Risks:
  - Bitfield logic is dense and ABI-dependent; subtle errors can create IR that mismatches AST offsets, race-semantics requirements, or tail-padding rules.
  - `computeVolatileBitfields()` contains conservative bailout logic; missing one overlap case would miscompile volatile accesses, but over-bailing loses ABI-specific optimization.
  - Nearly-empty virtual base storage and vtor-disp handling are easy regression points because storage ownership depends on recursive inheritance inspection.
  - `CGBitFieldInfo::MakeInfo` is marked vestigial but still used externally, so duplicate bitfield rules remain in two places.
- Study notes:
  - The debug assertions near the end of `ComputeRecordLayout` are valuable for understanding intended invariants: LLVM type size must match AST size, and field/bitfield offsets must be representable in the chosen storage.
  - The comments in `accumulateBitFields` are effectively the design spec for Clang’s non-Microsoft bitfield access-unit strategy.
