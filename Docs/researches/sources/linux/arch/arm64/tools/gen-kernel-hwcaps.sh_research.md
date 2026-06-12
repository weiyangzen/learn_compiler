# Research: sources/linux/arch/arm64/tools/gen-kernel-hwcaps.sh

## Purpose
This shell helper generates a build-time header or derived metadata file for the architecture subtree. It is a small pipeline script that validates input arguments, streams text transformations, and writes generated definitions. The header comment states: Generated file - do not edit.

## Important APIs/Data Structures
The file is mostly declarative; its API surface is expressed through local variables, generated text patterns, or build assignments rather than exported C symbols.

## Control Flow
Execution is linear: the script validates required arguments, emits a header prologue, pipes filtered input through text-processing commands, and finishes with the matching include guard epilogue.

## Dependencies
The generator depends on well-formed input files supplied by the build system; malformed records typically fail the build instead of degrading gracefully.

## Integration Points
The script integrates as a build rule helper: it reads a source header, emits derived internal macros, and feeds subsequent C compilation through generated includes.

## Risks
Generator scripts are sensitive to input format drift; if upstream description files change, the script may fail loudly or emit subtly incomplete definitions.

## Test/Build Signals
Build success depends on the script producing the generated header with the expected include guards and no parser/runtime errors.
