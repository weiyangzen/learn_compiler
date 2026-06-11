# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeHelper.h

Source group: `group-006440-3b9dd55ae405`
Grouped report: `Docs/researches/groups/group-006440-3b9dd55ae405_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeHelper.h`
- Purpose: declaration surface for the AMDGPU register-bank legalization helper and its waterfall metadata. It defines the API used by `AMDGPURegBankLegalize.cpp`.
- Important types: `WaterfallInfo` stores the SGPR-required divergent operand set and instruction range `[Start, End)` to wrap in a waterfall loop. `RegBankLegalizeHelper` owns machine-function, subtarget, MRI, uniformity info, RBI, remark emitter, rule table, bank pointers, and a large library of lowering helpers.
- Embedded configuration/constants: many canonical LLTs are predeclared (`S1/S16/S32/...`, `V2S16`, `V4S32`, pointer LLTs, etc.) plus convenient `VRegAttrs` for common SGPR/VGPR/VCC forms. These constants make the `.cpp` lowering code concise and bank-explicit.
- Public API: constructor plus `findRuleAndApplyMapping`. All other methods are private implementation details for applying rule IDs, executing waterfall loops, reshaping loads, lowering specific op families, and rebanking special instructions.
- Integration role: this header is purely internal to the AMDGPU backend’s GlobalISel legalization path; it couples strongly to `AMDGPURegBankLegalizeRules.h`, generic MIR classes, and machine optimization remark infrastructure.
- Risks/study notes: the breadth of helpers here signals that rule-driven legalization is extensive and type/bank specific. For navigation, use the method groups: mapping application, waterfall handling, generic load helpers, then opcode-family lowerings.
