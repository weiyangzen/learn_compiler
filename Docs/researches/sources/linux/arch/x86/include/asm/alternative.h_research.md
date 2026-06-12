# Research: sources/linux/arch/x86/include/asm/alternative.h

## Purpose
This header defines the x86 alternatives patching framework interface: the data structures, macros, and helper declarations used to replace instructions at boot or module load based on CPU features and mitigation state.

## Important APIs/Data Structures
- `struct alt_instr` is the packed descriptor format for one replaceable instruction region.
- Global section markers such as `__alt_instructions`, `__retpoline_sites`, `__return_sites`, `__cfi_sites`, and `__smp_locks` identify patchable code ranges.
- Core APIs include `alternative_instructions()`, `apply_alternatives()`, `apply_retpolines()`, `apply_returns()`, and `apply_seal_endbr()`.
- Macros such as `ALTERNATIVE`, `ALTERNATIVE_2`, `ALTERNATIVE_3`, `ALTERNATIVE_TERNARY`, `alternative_call`, and `LOCK_PREFIX` generate the metadata and replacement sections for both C inline asm and pure assembly.

## Control Flow
- Code authors annotate old and replacement instruction sequences with the macros in this header.
- Early x86 patching code later walks the `.altinstructions` and related sections, tests feature bits and flags, and patches the text in place.
- Additional helpers patch call thunks, ITS thunks, rethunk behavior, and SMP lock-prefix sites depending on config and runtime state.

## Dependencies
- Depends on x86 assembly support macros, objtool annotations, bug helpers, and multiple mitigation configs.
- Assembly and C both use this header through separate macro branches.

## Integration Points
- Used pervasively across x86 low-level code, mitigations, and paravirt/feature-specialized sequences.
- `hv_trampoline.S` in this work item includes it for ENDBR/patching-safe code generation.

## Risks
- This is core text-patching infrastructure; descriptor-size, section-format, or macro-layout regressions can break boot or mitigation correctness.
- The interface spans C and assembly, so compatibility changes are broad and fragile.

## Test/Build Signals
- Successful early boot on varied CPU feature sets is the primary runtime signal.
- Build-time health depends on objtool compatibility, section emission, and mitigation-config combinations.
