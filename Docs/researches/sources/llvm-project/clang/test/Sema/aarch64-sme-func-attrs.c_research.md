# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-func-attrs.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-func-attrs.c`
Purpose: comprehensive Sema test for SME function attributes, state-sharing attributes, compatibility rules, redeclarations, function-pointer conversions, C++ propagation, and VL-dependent warnings.

Important symbols/configuration: valid attributes include `__arm_streaming`, `__arm_streaming_compatible`, `__arm_locally_streaming`, `__arm_new`, `__arm_in`, `__arm_out`, `__arm_inout`, `__arm_preserves`, and `__arm_agnostic("sme_za_state")`. Negative sections cover incompatible combinations, invalid attribute arguments, missing states, conflicting state ownership, incorrect function pointer conversions, override mismatches, and unimplemented spill/fill scenarios. Later sections test VL-dependent `__SVInt8_t` arguments/returns across streaming-mode transitions and expect warnings.

Dependencies/integration: compiled with `+sme`, `+sme2`, `+sve`, `+bf16`, and `-Waarch64-sme-attributes`; dual C/C++ verification. This is a central integration test tying attribute syntax, type system effects, call rules, and diagnostics together.

Risks/study notes: this file encodes a large part of Clang’s SME frontend contract. The template and overload sections are especially important because they verify that SME attributes are type identity, not just decoration.
