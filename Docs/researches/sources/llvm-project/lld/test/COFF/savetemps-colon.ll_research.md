# Research: sources/llvm-project/lld/test/COFF/savetemps-colon.ll

## Purpose
Tests colon-valued `/lldsavetemps:<stage>` handling for ThinLTO links and validates the error for an unknown stage.

## Important APIs/Data Structures
`opt -thinlto-bc`, `lld-link /lldsavetemps:<stage>`, ThinLTO stages `preopt`, `promote`, `internalize`, `import`, `precodegen`, `combinedindex`, `prelink`, `resolution`, `ls`, `count`, and FileCheck.

## Control Flow
Two ThinLTO bitcode inputs are linked repeatedly, each time requesting a different saved temporary stage. The test counts generated files for each stage and then checks that an invalid stage name is rejected.

## Dependencies
Depends on ThinLTO pipeline staging, temporary file naming, and COFF driver option parsing.

## Integration Points
Covers LLD's user-facing diagnostics and artifact naming for distributed ThinLTO debugging workflows.

## Risks
Stage parsing regressions can silently skip requested artifacts or accept misspelled options that users rely on for build debugging.

## Test/Build Signals
The expected counts for each artifact pattern and `unknown /lldsavetemps value: notastage` are the validation signals.
