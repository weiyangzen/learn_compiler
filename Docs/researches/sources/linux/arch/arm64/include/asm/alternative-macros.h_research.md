# Research: sources/linux/arch/arm64/include/asm/alternative-macros.h

## Purpose
This header defines the arm64 alternative-patching machinery used in both C inline assembly and `.S` files. It describes how capability-dependent instruction sequences are recorded into `.altinstructions` and how replacement code or callbacks are encoded for later runtime patching.

## Important APIs/Data Structures
- The `ARM64_CB_SHIFT` and `ARM64_CB_BIT` constants partition capability IDs from callback-tagged alternatives.
- C-side string macros include `ALTINSTR_ENTRY`, `ALTINSTR_ENTRY_CB`, `ALTERNATIVE`, and `ALTERNATIVE_CB`.
- Assembly-side macros include `alternative_insn`, `alternative_if`, `alternative_if_not`, `alternative_else`, `alternative_endif`, `alternative_cb`, and `alternative_else_nop_endif`.
- Inline helper `alternative_has_cap_likely` uses an `asm goto` alternative sequence to turn a capability check into a patched branch decision.

## Control Flow
- At build time, the macros emit the default instruction stream plus metadata in `.altinstructions` and, where needed, replacement instructions in a subsection.
- At boot or module load time, the runtime alternative engine consumes that metadata and patches the live instruction stream based on CPU capabilities.
- Callback-based alternatives record a patch callback rather than replacement bytes, allowing dynamic instruction synthesis such as BHB or firmware conduit selection.

## Dependencies
- Includes capability definitions from `asm/cpucaps.h`, instruction definitions from `asm/insn-def.h`, and, for C mode, `linux/stringify.h`.
- Tied closely to the runtime APIs declared in `alternative.h`.

## Integration Points
- Used pervasively across arm64 low-level code, including speculation barriers, pointer authentication setup, timer reads, and assembler helpers.
- Provides a shared encoding format that must stay synchronized with the runtime patcher implementation and the `struct alt_instr` layout in `alternative.h`.

## Risks
- Length matching between original and replacement instruction sequences is enforced with `.org` tricks; mistakes here produce assembler or runtime patching failures.
- Callback alternatives use special capability encoding and therefore rely on the `ARM64_CB_SHIFT` contract remaining consistent.
- This machinery is security-sensitive because many mitigations and feature gates depend on it.

## Test/Build Signals
- Build-time validation occurs when mismatched alternative lengths cause assembly failures.
- Runtime correctness is visible indirectly through feature-specific behavior, such as patched barriers or erratum workarounds.
- Module code can also depend on this machinery via the module alternative application path declared in `alternative.h`.
