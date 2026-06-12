# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-camelback.cpp

## Purpose
This test verifies `modernize-loop-convert` variable-name generation when `NamingStyle` is configured as `camelBack`.

## Important APIs/Data Structures
- RUN passes `-config="{CheckOptions: {modernize-loop-convert.NamingStyle: 'camelBack'}}"`.
- Fixture arrays `arr` and `nums` are loop sources.
- Expected fixes validate generated element names in camel-back style.

## Control Flow
The file defines simple arrays and converts index loops. The main behavior under test is not loop eligibility but the synthesized range variable name derived from the container name.

## Dependencies
It includes the loop-convert input directory via `-I %S/Inputs/loop-convert`, though the file itself is small. It depends on the clang-tidy config option parser.

## Integration Points
This integrates loop-convert with naming-style configuration and collision avoidance in generated variable names.

## Risks
A regression could ignore the configured style, produce awkward capitalization, or generate a name that conflicts with existing identifiers.

## Test/Build Signals
The RUN line with `NamingStyle: 'camelBack'` passes only if diagnostics and fix-its use the expected camel-back element variable names.
