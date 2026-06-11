# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYSubtarget.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSubtarget.h`
- Purpose: declares the CSKY subtarget object, owned helper components, processor-family enum, and all backend feature accessors.
- Important symbols/configuration: stores `FrameLowering`, `RegInfo`, `InstrInfo`, `TLInfo`, `TSInfo`, processor-family enum values like `CK801`/`CK860V`, and a large set of booleans covering ISA generations, float units, DSP/vector features, ABI modes, and misc extensions.
- Dependencies: includes frame lowering, isel lowering, instr info, register info, and generated subtarget info.
- Integration role: this class is the feature-query hub used across instruction definitions, asm streamer attribute emission, register policy, and lowering decisions.
- Risks: heavy duplication between boolean fields, generated features, and convenience accessors. Semantic overlap like `hasFPUv2()`, `hasAnyFloatExt()`, `useHardFloat()`, and `useHardFloatABI()` can obscure which condition a caller really needs.
- Study notes: treat the accessors as the public contract; the raw booleans show the backend’s feature vocabulary.
