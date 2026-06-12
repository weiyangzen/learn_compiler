# Research: sources/llvm-project/lld/test/COFF/savetemps.ll

## Purpose
Checks default and enabled `/lldsavetemps` behavior for a simple LTO COFF link.

## Important APIs/Data Structures
`llvm-as`, `lld-link /lldsavetemps`, `llvm-dis`, `llvm-objdump`, LTO saved bitcode stages, and generated native object output.

## Control Flow
The IR module is assembled to bitcode and linked once without saved temporaries, where temp files must not exist. It is linked again with `/lldsavetemps`, where preopt, internalize, opt, precodegen bitcode and the LTO object must be readable.

## Dependencies
Depends on LTO pipeline artifact emission and Windows COFF object generation.

## Integration Points
Covers the basic COFF driver path for users debugging LTO transformations with saved intermediate files.

## Risks
Unconditional temp emission pollutes builds; missing enabled temp files blocks diagnostics for LTO miscompiles.

## Test/Build Signals
Negative `llvm-dis`/`llvm-objdump` checks before enabling and positive checks afterward validate behavior.
