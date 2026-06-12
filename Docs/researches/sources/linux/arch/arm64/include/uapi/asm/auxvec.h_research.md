# Research: sources/linux/arch/arm64/include/uapi/asm/auxvec.h

## Purpose
- Defines ARM64-specific ELF auxiliary vector entries visible to user space.

## Important APIs/data structures
- `AT_SYSINFO_EHDR` advertises the vDSO ELF header address.
- `AT_MINSIGSTKSZ` carries the minimum stack needed for signal delivery.
- `AT_VECTOR_SIZE_ARCH` documents how many architecture-specific auxv entries ARM64 contributes.

## Control flow
- Runtime loaders and libc consume these constants when parsing auxv entries populated by the kernel.

## Dependencies
- Self-contained UAPI header consumed by user-space ABI code.

## Integration points
- Ties the ARM64 kernel's process startup ABI to libc, dynamic linkers, and crash tooling.

## Risks
- Numeric changes are ABI breaking because user-space parsers treat these values as fixed protocol identifiers.

## Test/build signals
- Validated indirectly by ELF process startup and vDSO discovery rather than kernel-only builds.
