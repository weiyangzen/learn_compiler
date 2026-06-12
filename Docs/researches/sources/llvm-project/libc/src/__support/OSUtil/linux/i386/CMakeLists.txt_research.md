# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/i386/CMakeLists.txt

## Purpose
Declares Linux i386 syscall and vDSO header-library targets.

## Important APIs/Data Structures
Targets are `linux_i386_util` with `syscall.h` and `vdso` with `vdso.h`.

## Control Flow
CMake directly creates both header libraries.

## Dependencies
No explicit dependencies are listed in this file.

## Integration Points
Linux parent CMake depends on `.i386.linux_i386_util` for i386 OS utility builds and on the architecture vDSO target where needed.

## Risks
The listed file only shows target declarations; dependency completeness relies on included headers or broader CMake context. The actual `syscall.h` and `vdso.h` contents are outside this work item.

## Test/Build Signals
i386 Linux builds should verify both targets resolve and their headers compile in the full OSUtil build.
