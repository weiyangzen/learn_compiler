# Research: sources/llvm-project/flang/test/Driver/driver-error-cc1.cpp

## Purpose
Negative driver fixture verifying that unsupported `C++` input through Flang reports the expected `-cc1` style error.

## Important APIs/Data Structures
The source contains lit RUN/CHECK comments and minimal language text; the meaningful data is the file extension/input kind.

## Control Flow
Lit runs `%flang` under `not`, the driver classifies the input, rejects it for Flang compilation, and FileCheck validates the diagnostic.

## Dependencies
Depends on Flang driver input classification, lit `not`, and FileCheck.

## Integration Points
Integrated with driver tests that keep Flang's supported-language surface explicit.

## Risks
Risks are diagnostic text drift and accidental acceptance/forwarding of C or C++ inputs in this driver path.

## Test/Build Signals
Test signal is the Driver lit test seeing a nonzero exit and expected error text.
