# Research: sources/linux/include/linux/user.h

## Purpose
Acts as the generic Linux include wrapper for architecture-specific user register and core-dump definitions. The file intentionally delegates its entire interface to `asm/user.h`.

## Important APIs/Data Structures
This header defines no local structures or functions. Its exported surface is whatever the selected architecture provides through `asm/user.h`, commonly user register layouts and related process-state definitions.

## Control Flow
Including code requests `linux/user.h`; the preprocessor redirects to the architecture implementation. There is no runtime control flow in this file.

## Dependencies
Depends entirely on the active architecture's `asm/user.h`. That dependency is selected by the kernel build system and architecture include path.

## Integration Points
Used by architecture-neutral code that needs user-state definitions without spelling an architecture include directly. It is a compatibility and layering shim.

## Risks
Because the ABI comes from architecture headers, behavior and structure layout vary by target. Adding local definitions here would risk conflicting with arch-provided ABI. Missing arch support appears as compile errors in users of this wrapper.

## Test/Build Signals
Build validation is cross-architecture compilation of code including `linux/user.h`. There are no direct runtime tests for this one-line wrapper; ABI tests belong to the architecture-specific user headers and core-dump or ptrace paths.
