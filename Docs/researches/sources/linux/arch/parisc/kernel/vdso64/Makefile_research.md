# Research: sources/linux/arch/parisc/kernel/vdso64/Makefile

## Purpose
This Makefile controls how the local PARISC objects, generated headers, or embedded images are built and wired into Kbuild.

## Important APIs/Data Structures
- Important build directives: `KCOV_INSTRUMENT := n`; `GCOV_PROFILE := n`; `UBSAN_SANITIZE := n`; `KASAN_SANITIZE := n`; `KCSAN_SANITIZE := n`; `obj-vdso64 = note.o sigtramp.o restart_syscall.o`; `obj-cvdso64 = vdso64_generic.o`; `targets := $(obj-vdso64) $(obj-cvdso64) vdso64.so`.

## Control Flow
Control flow is build-time only: Kbuild expands the declared variables, evaluates pattern rules, and invokes the referenced tools or scripts when the target artifacts are requested.

## Dependencies
- Depends on the source files, scripts, and Kbuild variables named in the target and rule declarations.

## Integration Points
- Feeds generated or built artifacts into the surrounding PARISC build graph.

## Risks
- Wrong target or dependency declarations can leave stale generated headers or missing objects at link time.

## Test/Build Signals
- Build signal comes from successful generation or linkage of the declared targets and rules in this file.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
