# Research: sources/linux/arch/arc/include/asm/shmparam.h

## Purpose
Declares ARC architecture interfaces, constants, or inline helpers for `shmparam.h`.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
This header is primarily declarative. Compile-time configuration selects definitions and any inline helpers simply transform ARC-specific state into the shapes expected by generic kernel code.

## Dependencies
- Has few explicit includes; dependencies are mostly compile-time conventions and neighboring ARC architecture files.

## Integration Points
Integrated by inclusion from ARC arch code and, where applicable, by generic kernel subsystems that expect arch hooks or type definitions.

## Risks
Header-only ARC contracts can fail silently if compile-time configuration or paired implementation files drift away from the assumptions captured here.

## Test/Build Signals
Validated indirectly by any object that includes this header.
