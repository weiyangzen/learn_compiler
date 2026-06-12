# Research: sources/linux/arch/arm64/tools/gen-cpucaps.awk

## Purpose
This AWK generator transforms an arm64 architecture description input into a generated header consumed during kernel builds. It centers on fatal to validate records and emit C preprocessor definitions. The file comment states: Generated file - do not edit.

## Important APIs/Data Structures
Key named items: fatal.

## Control Flow
Execution is record-oriented: BEGIN initializes state, pattern/action blocks validate and transform each input line, nested block helpers enforce grammar, and END checks for unmatched structures before printing the closing guard.

## Dependencies
The generator depends on well-formed input files supplied by the build system; malformed records typically fail the build instead of degrading gracefully.

## Integration Points
The generated header is consumed by later C/assembly compilation steps rather than linked directly; the build system invokes this script from the matching architecture `Makefile`.

## Risks
Generator scripts are sensitive to input format drift; if upstream description files change, the script may fail loudly or emit subtly incomplete definitions.

## Test/Build Signals
Build success depends on the script producing the generated header with the expected include guards and no parser/runtime errors.
