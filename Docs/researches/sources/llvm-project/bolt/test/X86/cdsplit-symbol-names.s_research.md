# Research: sources/llvm-project/bolt/test/X86/cdsplit-symbol-names.s

## Purpose
This test verifies section names and fragment symbol names produced by cdsplit, especially `.text.warm` and `.text.cold` outputs.

## Important APIs/Data Structures
The key symbols are `chain`, `dummy`, and `main`. `chain` has hot, warm, and cold-looking regions including a high-count loop; `dummy` has cold blocks that should become a cold fragment.

## Control Flow
`main` calls `chain` and `dummy`. `chain` branches from entry into hot, warm chain, and loop blocks based on profile counts. `dummy` branches between a common next block and cold blocks.

## Dependencies
The test depends on `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, `llvm-objdump`, and `FileCheck`.

## Integration Points
It targets BOLT's `--split-functions --split-strategy=cdsplit --call-scale=2` pipeline and symbol table emission.

## Risks
Incorrect fragment naming can break tools that consume BOLT-generated symbols. Warm fragments must not be mislabeled cold, and cold fragments must keep the original function association.

## Test/Build Signals
`llvm-objdump --syms` must show a pseudo object, `.text.warm` with `chain.warm`, and `.text.cold` with `dummy.cold`.

