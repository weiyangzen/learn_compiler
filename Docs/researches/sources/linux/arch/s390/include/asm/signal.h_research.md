# Research: sources/linux/arch/s390/include/asm/signal.h

## Purpose

Bridges the s390 userspace signal ABI into kernel-internal signal handling by re-exporting signal-set sizing and restorer capability macros.

## Important APIs/Data Structures

- Key macros/constants: `_ASMS390_SIGNAL_H`, `_NSIG`, `_NSIG_BPW`, `_NSIG_WORDS`, `__ARCH_HAS_SA_RESTORER`.
- Direct dependencies pulled into the interface: `<uapi/asm/signal.h>`, `<asm/sigcontext.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<uapi/asm/signal.h>`, `<asm/sigcontext.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 26 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
