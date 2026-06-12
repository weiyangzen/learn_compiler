# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/AndroidTidyModule.cpp

## Purpose
registers Android platform clang-tidy checks and the module anchor.

## Important APIs/Data Structures
- `AndroidModule : ClangTidyModule`
- `addCheckFactories`
- `CloexecAccept4Check as android-cloexec-accept4`
- `CloexecAcceptCheck as android-cloexec-accept`
- `CloexecCreatCheck as android-cloexec-creat`
- `CloexecDupCheck as android-cloexec-dup`
- `CloexecEpollCreate1Check as android-cloexec-epoll-create1`
- `CloexecEpollCreateCheck as android-cloexec-epoll-create`
- `CloexecFopenCheck as android-cloexec-fopen`
- `CloexecInotifyInit1Check as android-cloexec-inotify-init1`
- `CloexecInotifyInitCheck as android-cloexec-inotify-init`
- `CloexecMemfdCreateCheck as android-cloexec-memfd-create`
- `CloexecOpenCheck as android-cloexec-open`
- `CloexecPipeCheck as android-cloexec-pipe`

## Control Flow
Module initialization enters `addCheckFactories()`, registers each user-facing check name with `ClangTidyCheckFactories`, and uses a static `ClangTidyModuleRegistry::Add` plus anchor variable so the linker preserves registration.

## Dependencies
Direct includes: `"../ClangTidy.h"`, `"../ClangTidyModule.h"`, `"CloexecAccept4Check.h"`, `"CloexecAcceptCheck.h"`, `"CloexecCreatCheck.h"`, `"CloexecDupCheck.h"`, `"CloexecEpollCreate1Check.h"`, `"CloexecEpollCreateCheck.h"`, `"CloexecFopenCheck.h"`, `"CloexecInotifyInit1Check.h"`.

## Integration Points
Integrated through `ClangTidyModuleRegistry`; `.clang-tidy` configurations and lit tests refer to the registered check names in this file.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid.
