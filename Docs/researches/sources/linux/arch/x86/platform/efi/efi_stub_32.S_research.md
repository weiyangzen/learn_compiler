# Research: sources/linux/arch/x86/platform/efi/efi_stub_32.S

## Purpose
`efi_stub_32.S` provides the IA32 assembly trampoline used to invoke `SetVirtualAddressMap()` in physical mode with paging disabled.

## Important APIs/data structures
- `efi_call_svam`: assembly entrypoint.
- It expects pointers to the EFI runtime table and the Linux-side `efi.runtime` storage so it can update the runtime-services pointer after the firmware remap.

## Control flow
The stub saves registers, jumps to its flat-mapped alias, disables paging by clearing `CR0.PG`, converts the stack to a flat-mapped address, calls the firmware runtime service, copies back the remapped runtime-services table pointer, and reenables paging before returning.

## Dependencies
It depends on fixed kernel virtual/physical offset assumptions from `__PAGE_OFFSET`, structure offsets from `asm-offsets.h`, and the EFI runtime table layout.

## Integration points
`efi_32.c` calls this stub from `efi_set_virtual_address_map()` when entering EFI virtual mode on 32-bit x86.

## Risks
This code runs during an address-space transition with interrupts disabled. Any register, stack, or mapping mistake can hard-fault the machine.

## Test/build signals
The signal is successful transition to EFI virtual mode on 32-bit systems. Build linkage comes from `efi_stub_$(BITS).o` in the EFI Makefile.
