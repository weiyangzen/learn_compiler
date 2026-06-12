# Research: sources/linux/arch/arm64/kernel/vdso/Makefile

## Purpose
- Describes how the arm64 64-bit vDSO shared object is built, linked, stripped, and verified.
- Also generates the `include/generated/vdso-offsets.h` header from symbols in the debug vDSO image.

## Important APIs/Data Structures
- `obj-vdso := vgettimeofday.o note.o sigreturn.o vgetrandom.o vgetrandom-chacha.o` is the core object set.
- `ldflags-y`, `CC_FLAGS_REMOVE_VDSO`, and `CC_FLAGS_ADD_VDSO` define the unusual compilation and linking environment.
- `gen_vdso_offsets.sh` is used in the `vdsosym` rule to create exported offset macros.

## Control Flow
- Compiles vDSO objects with a reduced and tightly controlled flag set.
- Links `vdso.so.dbg` via the linker script, runs the generic vDSO checker, then strips to produce `vdso.so`.
- Runs `nm | gen_vdso_offsets.sh | sort` to produce `include/generated/vdso-offsets.h`.

## Dependencies
- Depends on `lib/vdso/Makefile.include`, the local linker script, the helper script, and configuration flags such as `CONFIG_ARM64_BTI_KERNEL`.
- vDSO object compilation deliberately removes many kernel-wide flags like ftrace, LTO, CFI, stack protector, and SCS.

## Integration Points
- The resulting `vdso.so` is embedded by `vdso-wrap.S`.
- Generated symbol offsets are consumed by code that needs constant offsets into the shared object.

## Risks
- The vDSO build intentionally diverges from normal kernel CFLAGS; accidentally inheriting ordinary kernel instrumentation can break the ELF or runtime ABI.
- Orphan section handling and a single-segment link layout are part of the contract, so linker behavior matters.

## Test/Build Signals
- `cmd_vdso_check` from the generic include is an explicit post-link validation step.
- BTI-specific `-z force-bti` shows the build encodes architecture feature notes into the resulting shared object.
- Separate debug and stripped images provide a clear artifact boundary for symbol generation vs runtime embedding.
