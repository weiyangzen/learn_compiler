# Research: sources/linux/arch/arm64/include/uapi/asm/Kbuild

## Purpose
- Declares which ARM64 UAPI headers are generated as syscall exports and which are inherited from generic UAPI during the build.

## Important APIs/data structures
- `syscall-y += unistd_64.h` marks the generated 64-bit syscall header as an exported UAPI artifact.
- `generic-y += kvm_para.h` tells the UAPI build to reuse the generic `kvm_para.h` header.

## Control flow
- Kbuild reads these variables while preparing exported UAPI headers for installation or in-tree generated includes.

## Dependencies
- Depends on the kernel UAPI export machinery and the ARM64 syscall header generation flow.

## Integration points
- This file is part of the architecture-to-build-system contract rather than the runtime kernel ABI.

## Risks
- An omitted export can disappear from installed headers without a C compilation error inside the kernel tree.

## Test/build signals
- Header export and `make headers_install` behavior are the clearest build signals.
