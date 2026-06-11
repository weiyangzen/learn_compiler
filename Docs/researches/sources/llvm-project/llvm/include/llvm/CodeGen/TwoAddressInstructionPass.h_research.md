# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TwoAddressInstructionPass.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TwoAddressInstructionPass.h`
Purpose: declares the new-pass-manager machine pass that rewrites tied/two-address operands. Important symbols/configuration: `TwoAddressInstructionPass::run` and `getSetProperties()` returning `MachineFunctionProperties().setTiedOpsRewritten()`. Dependencies are just machine pass-manager types. Integration role: property-setting normalization pass in the MIR pipeline before later passes assume tied operands have been legalized into the expected form. Risks/study notes: implementation is elsewhere, so this header mostly documents the pass contract via the property bit.
