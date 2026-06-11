# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineFunctionInfo.cpp

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineFunctionInfo.cpp`
- Purpose: implements AArch64-specific per-function metadata initialization, MIR YAML projection, and policy helpers for return-address signing, shadow call stack, unwind info, stack probing, and ELF signed GOT.
- Important symbols/config: YAML bridge helpers (`yaml::AArch64FunctionInfo`, `initializeBaseYamlFields`), constructor logic for `AArch64FunctionInfo`, and policy helpers like `shouldSignReturnAddress`, `needsShadowCallStackPrologueEpilogue`, `needsDwarfUnwindInfo`, `needsAsyncDwarfUnwindInfo`. Helper functions parse function/module attributes such as `sign-return-address`, `sign-return-address-key`, `ptrauth-returns`, `stack-probe-size`, `probe-stack`, and module flag `ptrauth-elf-got`.
- Dependencies: `AArch64Subtarget`, `AArch64InstrInfo`, LLVM IR attributes/metadata, `MCAsmInfo`, and frame info queries for LR spill detection.
- Integration role: initializes target-specific function state consumed throughout AArch64 backend passes, including MC lowering, frame lowering, and security/unwind codegen.
- Risks: behavior is highly attribute- and target-dependent. Windows defaults differ for return-address key and stack probing; ELF signed GOT depends on a module flag; async unwind is disabled for `minsize` due to missing epilogue coverage. Fatal errors are used for unsupported probe kinds or missing `x18` reservation under shadow call stack.
- Study notes: constructor plus `GetSignReturnAddress`/`ShouldSignWithBKey`/`hasELFSignedGOTHelper` explain most of the target policy encoded here. The lazy caching in `needsDwarfUnwindInfo` and `needsAsyncDwarfUnwindInfo` is worth noting.
