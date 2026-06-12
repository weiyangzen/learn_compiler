# Research: sources/linux/arch/s390/purgatory/Makefile

## Purpose
Defines how the s390 kexec purgatory image is compiled, linked, checked for unresolved symbols, and
wrapped into the final object consumed by the kernel build.

## Important APIs/Data Structures
Important build variables are `purgatory-y`, `PURGATORY_OBJS`, `PURGATORY_LDFLAGS`,
`LDFLAGS_purgatory`, `LDFLAGS_purgatory.chk`, and `OBJCOPYFLAGS_purgatory.ro`. The rules for
`sha256.o`, `mem.o`, `purgatory`, `purgatory.chk`, `purgatory.ro`, and `kexec-purgatory.o` define
the artifact chain.

## Control Flow
The flow is: compile the freestanding object list, link a relocatable `purgatory`, link a second
non-relocatable `purgatory.chk` only to catch unresolved symbols, strip/debug-clean the checked
image into `purgatory.ro`, and finally embed that blob into `kexec-purgatory.o`. The file also
forces a very constrained freestanding flag set suitable for running between kernels.

## Dependencies
Depends on the kernel build system, `lib/crypto/sha256.c`, `arch/s390/lib/mem.S`, and the linker
script `purgatory.lds.S`. It intentionally avoids normal kernel conveniences such as stack
protector, common BSS assumptions, and standard libraries.

## Integration Points
Integration is with the s390 kexec path: the resulting `kexec-purgatory.o` is linked into the kernel
and later copied into crash or normal kexec images. The unresolved-symbol check is especially
important because the main relocatable link would otherwise hide missing references.

## Risks
The biggest risks are build-flag drift and silent unresolved symbols if the `purgatory.chk` stage
were removed or misconfigured. Because the binary runs in a tiny freestanding environment, any
accidental dependency on ordinary kernel runtime support would break at handoff time.

## Test/Build Signals
This file itself is all build signal: its artifacts, special flags, and explicit `.chk` validation
step are the test surface. There are no runtime tests here apart from successful purgatory execution
during kexec.
