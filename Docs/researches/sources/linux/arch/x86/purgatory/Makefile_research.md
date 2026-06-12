# Research: sources/linux/arch/x86/purgatory/Makefile

## Purpose
This Makefile builds the standalone x86 kexec purgatory image and strips away normal kernel build options that would make the resulting binary unsuitable for kexec transition use.

## Important APIs/Data Structures
- `purgatory-y` lists the objects included in the purgatory image.
- `PURGATORY_CFLAGS` and `PURGATORY_CFLAGS_REMOVE` build a freestanding, small-model, hidden-symbol binary without stack protector, profiling, retpoline, LTO, or CFI baggage.
- Separate `purgatory.ro` and `purgatory.chk` link targets ensure relocatable output and unresolved-symbol checking.
- `kexec-purgatory.o` embeds the produced purgatory image back into the kernel build.

## Control Flow
- Kbuild compiles the purgatory object set with custom flags, links `purgatory.ro`, links `purgatory.chk` to catch unresolved symbols, and then generates the embedding object.
- Support objects `string.o` and `sha256.o` are compiled from external source files under the same stripped-down flag regime.

## Dependencies
- Depends on the x86 boot compressed string code, generic SHA-256 code, and the kexec build flow.

## Integration Points
- Produces the freestanding binary blob later embedded by `kexec-purgatory.S`.

## Risks
- The custom flag filtering is essential; reintroducing normal kernel features can emit sections or symbols that kexec cannot handle.
- The standalone image has strict ABI and relocation constraints.

## Test/Build Signals
- Successful production of both `purgatory.ro` and `purgatory.chk` is the primary build signal.
