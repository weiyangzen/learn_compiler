# Research: sources/linux/arch/x86/platform/efi/Makefile

## Purpose
This Makefile defines which EFI support objects are built for x86 and explicitly disables some instrumentation that is unsafe or noisy in firmware-facing code.

## Important APIs/data structures
- `KASAN_SANITIZE := n`
- `GCOV_PROFILE := n`
- `obj-$(CONFIG_EFI) += memmap.o quirks.o efi.o efi_$(BITS).o efi_stub_$(BITS).o`
- `obj-$(CONFIG_EFI_MIXED) += efi_thunk_$(BITS).o`
- `obj-$(CONFIG_EFI_RUNTIME_MAP) += runtime-map.o`

## Control flow
There is no runtime flow. Build-time selection includes common EFI code, arch-width-specific C and assembly stubs, mixed-mode thunking, and optional runtime-map support based on Kconfig symbols and `$(BITS)`.

## Dependencies
It depends on `CONFIG_EFI`, `CONFIG_EFI_MIXED`, `CONFIG_EFI_RUNTIME_MAP`, and the x86 build variable `BITS`.

## Integration points
This is the central build manifest for x86 EFI runtime support. It binds common, 32-bit, 64-bit, and mixed-mode pieces into one platform subsystem.

## Risks
Instrumentation disabling is intentional; reenabling sanitizers or gcov here would likely distort firmware-facing control paths. A wrong `$(BITS)` resolution would also pick the wrong stub/object pair.

## Test/build signals
Successful width-specific object selection and mixed-mode thunk inclusion are the relevant build signals.
