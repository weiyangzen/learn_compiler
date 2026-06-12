# Research: sources/linux/arch/um/include/linux/virtio-uml.h

## Purpose
- Adds a UML-specific Linux header surface for `virtio-uml.h`, exposing small architecture hooks to otherwise generic subsystems.

## Important APIs/Data Structures
- Primary callable surface includes `virtio_uml_set_no_vq_suspend`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.

## Dependencies
- Dependencies are minimal and mostly compile-time.

## Integration Points
- Integration is mostly via normal inclusion and direct callers.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
