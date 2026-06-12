# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/linux/export.h

## Purpose
Provides no-op definitions for kernel export macros used by imported assembly in userspace builds.

## Important APIs/Data Structures
Defines `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, and `EXPORT_SYMBOL_KASAN` as empty macros.

## Control Flow
No runtime flow; the preprocessor removes export annotations.

## Dependencies
Depends on assembly sources including `<linux/export.h>` through the selftest include path.

## Integration Points
Allows kernel-derived copy/memory routines to compile without pulling in kernel module export infrastructure.

## Risks
If assembly relies on side effects from export macros in the future, these no-ops would hide the need for a richer shim.

## Test/Build Signals
Build success of assembly targets is the only signal.
