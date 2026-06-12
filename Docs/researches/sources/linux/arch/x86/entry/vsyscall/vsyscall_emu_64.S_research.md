# Research: sources/linux/arch/x86/entry/vsyscall/vsyscall_emu_64.S

## Purpose
Defines the physical contents of the legacy x86-64 vsyscall page: three fixed-address syscall stubs for `gettimeofday`, `time`, and `getcpu`.

## Important APIs/Data Structures
The file defines the page-aligned object `__vsyscall_page`. At offsets spaced 1024 bytes apart it places `mov $__NR_*, %rax; syscall; ret; int3` sequences for the three supported services.

## Control Flow
If execution reaches the mapped page directly, each stub loads the proper syscall number, executes `syscall`, returns, and then has an `int3` pad. The surrounding `.balign` directives enforce the historical fixed offsets expected by the ABI.

## Dependencies
Depends on x86-64 syscall numbers and page-size macros. Runtime mapping and user accessibility are controlled by `vsyscall_64.c`.

## Integration Points
This is the executable artifact used when full vsyscall emulation maps a real page. The policy code in `vsyscall_64.c` also relies on the fixed layout when decoding addresses to service numbers.

## Risks
The code is tiny but ABI-frozen. Any change in offset, instruction sequence, or page size would break old user-space binaries that hard-code the vsyscall addresses.

## Test/Build Signals
Build signals are the presence of a 4096-byte `__vsyscall_page` object with the expected aligned stubs. Runtime signals are successful execution or fault-emulation of the three legacy services from their historical fixed addresses.
