# Research: sources/llvm-project/lld/MachO/Target.cpp

## Purpose
Defines the Mach-O backend's global `target` pointer, which records the active architecture-specific `TargetInfo` implementation selected by driver/config setup.

## Important APIs/Data Structures
The only exported object is `TargetInfo *macho::target = nullptr`.

## Control Flow
There is no local algorithm; other setup code assigns `target` before writer and relocation passes query target properties.

## Dependencies
Depends only on `Target.h` and the `lld::macho` namespace.

## Integration Points
Every Mach-O component that needs pointer width, relocation attributes, stub sizes, page size, or architecture hooks reads this global.

## Risks
Any use before initialization will crash or dereference null. Because it is global state, repeated in-process links need reset discipline from the broader linker context.

## Test/Build Signals
The build fails quickly if declarations drift. Mach-O backend tests indirectly validate that the selected target is initialized before synthetic section creation and writing.
