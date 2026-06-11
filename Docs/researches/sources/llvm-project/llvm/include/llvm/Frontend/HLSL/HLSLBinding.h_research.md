# Research: sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLBinding.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLBinding.h`
- Purpose: represent, analyze, and allocate HLSL/DXIL resource register bindings across resource classes and register spaces.
- Main types: `BindingInfo`, nested `BindingRange`, `RegisterSpace`, `BindingSpaces`; `Binding`; `BoundRegs`; `BindingInfoBuilder`.
- Important APIs: `RegisterSpace::findAvailableBinding`, `BindingSpaces::getOrInsertSpace`, `BindingInfo::findAvailableBinding`, `BindingInfoBuilder::trackBinding`, `calculateBindingInfo`, `takeBoundRegs`, `findOverlapping`, `BoundRegs::findBoundReg`.
- Data model: tracks free binding ranges rather than occupied ranges, separately for SRV/UAV/CBuffer/Sampler spaces. `Binding` carries a generic `Cookie` for caller-owned provenance.
- Dependencies: DXIL ABI enums, `SmallVector`, STL extras/functional helpers, `llvm_unreachable`.
- Integration role: supports both overlap detection and implicit binding assignment for HLSL compilation/root-signature analysis.
- Risks/study notes: unbounded arrays are represented by `UpperBound == ~0U` / `Size == -1`, so boundary logic is sentinel-heavy; `takeBoundRegs` asserts sorted bindings, meaning callers must run `calculateBindingInfo` first.
