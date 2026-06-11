# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEAttributes.cpp

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEAttributes.cpp`

- **Purpose:** Implementation of helper logic for parsing, validating, and enriching AArch64 SME function/call attributes, especially around streaming mode and ZA/ZT0 state.
- **Important symbols:** `SMEAttrs::validate`, `SMEAttrs(AttributeList)`, `addKnownFunctionAttrs`, `SMECallAttrs::requiresSMChange`, and `SMECallAttrs(CallBase, RTLIB info)`.
- **Dependencies/configuration:** Reads string-valued function attributes such as `aarch64_pstate_sm_enabled`, `aarch64_in_za`, `aarch64_new_zt0`, and `aarch64_za_state_agnostic`. It also maps known runtime libcalls via `RTLIB::RuntimeLibcallsInfo`.
- **Integration role:** Supplies a compact bitmask interpretation layer for call lowering / SME ABI decisions. The runtime-libcall enrichment avoids needing explicit IR attrs on known helper routines.
- **Risks/quirks:** Validation is `assert`-based, so invalid combinations are guarded in debug builds, not via recoverable diagnostics here. Direct-call constructor logic also asserts that callsite SME attrs do not contradict the callee declaration. `invoke` is treated specially by clearing callee ZA-agnostic state.
- **Study notes:** The runtime-libcall table is small but important: SME ABI helper routines are marked `SM_Compatible` and sometimes `SME_ABI_Routine`, which directly affects later lazy-save and mode-switch decisions.
