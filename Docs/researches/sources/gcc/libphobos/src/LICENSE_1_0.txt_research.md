# Research: sources/gcc/libphobos/src/LICENSE_1_0.txt

## Purpose
This file contains the Boost Software License 1.0 text for Phobos source material distributed under Boost terms.

## Important APIs/data structures
- No executable APIs or data structures.
- The operative content is the permission grant, notice-retention requirement, and warranty disclaimer.

## Control flow
- No runtime or build control flow.
- Practical flow is legal/compliance oriented: covered source distributions should retain the license text.

## Dependencies
- Depends on packaging and attribution workflows rather than code.
- Referenced by source headers that describe Boost-licensed Phobos content.

## Integration points
- Pairs with source files in `src/` and imported runtime/library code that cite the Boost license.
- Important for downstream redistributors splitting license bundles by subcomponent.

## Risks
- Mixed licensing in `libphobos` makes it easy to overlook this file if a distributor only focuses on GCC’s GPL/Runtime Exception notices.

## Test/build signals
- No build behavior.
- Presence and consistency with source headers are the only meaningful signals.
