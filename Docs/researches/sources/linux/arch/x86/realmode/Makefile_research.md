# Research: sources/linux/arch/x86/realmode/Makefile

## Purpose
This Makefile drives construction of the x86 realmode support blob and its wrapper objects while disabling sanitizers that cannot work in that environment.

## Important APIs/Data Structures
- `KASAN_SANITIZE := n` and `KCSAN_SANITIZE := n` disable sanitizer instrumentation.
- `subdir- := rm` points Kbuild at the nested realmode build directory.
- `obj-y += init.o` and `rmpiggy.o` build the wrapper pieces.
- The final rule forces creation of `rm/realmode.bin`, which `rmpiggy.o` depends on.

## Control Flow
- Kbuild first enters the `rm` subdirectory to build `realmode.bin`, then packages it via `rmpiggy.o` into the normal x86 build.

## Dependencies
- Depends on the nested `rm` build scripts and objects outside this subset.

## Integration Points
- Build-time bridge between the special realmode binary and the rest of the x86 kernel image.

## Risks
- Sanitizer or instrumentation leakage into this path would break linking or runtime assumptions.
- The generated binary dependency means failures often surface one level deeper in the `rm` subbuild.

## Test/Build Signals
- Successful creation of `rm/realmode.bin` is the key build signal for this file’s logic.
