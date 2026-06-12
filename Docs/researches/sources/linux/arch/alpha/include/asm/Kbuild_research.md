# Research: sources/linux/arch/alpha/include/asm/Kbuild

## Purpose
This Kbuild fragment declares which Alpha architecture headers are generated versus inherited from generic implementations. It controls header export/build behavior for the Alpha `asm/` include tree.

## Important APIs/data structures
- `generated-y += syscall_table.h`: marks an Alpha-specific generated header.
- `generic-y += ...`: maps Alpha `asm/` header names to generic replacements for `agp.h`, `asm-offsets.h`, `kvm_para.h`, `mcs_spinlock.h`, `ring_buffer.h`, and `text-patching.h`.

## Control flow
There is no runtime control flow. During the kernel build, Kbuild reads these assignments to decide which headers to synthesize locally and which to source from `asm-generic` or other generic infrastructure.

## Dependencies
- Linux Kbuild machinery.
- The generic header implementations named in `generic-y`.

## Integration points
- Affects all compilation units including Alpha `asm/` headers.
- Tells the architecture build not to maintain local copies of several facilities that are fully generic.

## Risks
- Incorrect `generic-y` mappings would redirect includes to the wrong ABI/API definitions.
- Missing generated header rules would surface as build failures in any code including `asm/syscall_table.h`.

## Test/build signals
- Validation is entirely build-system oriented: successful header generation, include resolution, and absence of stale architecture-specific copies.
