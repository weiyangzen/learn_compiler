# Research: sources/linux/arch/powerpc/kernel/audit_32.h

## Purpose
Declares the 32-bit PowerPC syscall-classification helper used by audit code to bucket compat syscalls.

## Important APIs/Data Structures
- Key macros: __AUDIT_32_H__
- Exported declarations: extern int ppc32_classify_syscall(unsigned);

## Control Flow
Control flow is limited or indirect; the file mainly feeds build-time or include-time decisions.

## Dependencies
- Notable compile-time symbols: __AUDIT_32_H__

## Integration Points
Integrated as part of the PowerPC architecture subtree.

## Risks
The main risk is silent divergence between declarative definitions here and the code or build logic that expects them.

## Test/Build Signals
The main signal is successful inclusion in the intended build or call path.
