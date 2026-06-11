# Research: sources/llvm-project/clang/lib/Driver/ToolChains/HLSL.cpp

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/HLSL.cpp`
- Purpose: implements HLSL-specific tool jobs and argument translation for DXIL, SPIR-V, Metal conversion, root-signature extraction, and validation.
- Important symbols/config:
  - `isLegalShaderModel()`, `tryParseTriple()`, and `tryParseProfile()` convert target profiles like `ps_6_0` into LLVM triples and validate allowed shader-model/environment combinations.
  - `isLegalValidatorVersion()` validates `-dxil-validator-version`.
  - `getSpirvExtOperand()/getSpirvExtArg()` translate `-fspv-extension=` values into `-mllvm -spirv-ext=...`.
  - `Validator`, `MetalConverter`, `LLVMObjcopy` `ConstructJob()` methods wrap `dxv`/`spirv-val`, `metal-shaderconverter`, and `llvm-objcopy`.
  - `HLSLToolChain::TranslateArgs()` is the main compatibility layer from DXC-style options to clang/cc1 options.
  - `ValidationInfo`, `requiresBinaryTranslation()`, `requiresObjcopy()`, and `isLastOutputProducingJob()` control pipeline staging and final-output ownership.
- Dependencies: `CommonArgs`, `Compilation`, `Job`, LLVM `Triple`, `StringSwitch`, `VersionTuple`, and C++ `regex`.
- Integration role: this file is the driver-side policy engine for HLSL, deciding profile legality, tool selection, argument rewriting, and post-compile tool chaining.
- Risks:
  - SPIR-V extension validation uses a permissive regex and then forwards strings into backend parsing.
  - Several tools are enforced with `assert()` (`spirv-val`, `dxv`), so missing binaries are tolerated only in higher-level validation checks, not in raw job construction.
  - `-Fre` is only partially supported and explicitly gated to Metal flows.
  - Output-job determination depends on execution order assumptions across validation/translation/objcopy steps.
- Study notes: the most valuable reading path is `TranslateArgs()` first, then `getValidationInfo()/isLastOutputProducingJob()`, then the per-tool `ConstructJob()` implementations.
