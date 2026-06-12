# Research: sources/linux/tools/testing/selftests/kvm/lib/elf.c

## Purpose
This file loads 64-bit ELF program images into a KVM selftest guest's virtual address space. It is used during VM creation to copy the selftest executable's loadable segments into guest memory.

## Important APIs/data structures
The internal `elfhdr_get()` validates and reads `Elf64_Ehdr`. The exported API is `kvm_vm_elf_load(struct kvm_vm *vm, const char *filename)`. It uses `Elf64_Ehdr`, `Elf64_Phdr`, VM allocation through `__vm_alloc()`, address translation through `addr_gva2hva()`, and checked I/O through `test_read()`.

## Control flow
`elfhdr_get()` opens the file, validates ELF magic, 64-bit class, host-matching endianness, current version, and expected program/section header sizes. `kvm_vm_elf_load()` opens the ELF, reads the header, iterates program headers, skips non-`PT_LOAD` entries, allocates guest virtual memory covering each load segment, zeros the full memory range, seeks to file-backed bytes, and copies them into guest memory.

## Dependencies
The file depends on Linux ELF definitions, host endian macros, `test_util.h`, and `kvm_util.h`. It assumes host and guest ELF endianness match and only supports ELFCLASS64.

## Integration points
`kvm_util.c` calls `kvm_vm_elf_load(vm, program_invocation_name)` during `__vm_create()` so guest code can execute from the same test binary image.

## Risks
Segment permissions are not enforced; a TODO notes that `p_flags` are ignored. The loader asserts exact placement at requested virtual addresses, so any preexisting allocation overlap is fatal.

## Test/build signals
Passing VM creation implicitly validates ELF loading. Failure signals include invalid ELF assertions, failed seeks/reads, or inability to allocate the requested guest virtual segment.
