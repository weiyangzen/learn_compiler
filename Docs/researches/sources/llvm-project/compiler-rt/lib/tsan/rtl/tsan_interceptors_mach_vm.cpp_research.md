# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interceptors_mach_vm.cpp

## Purpose
This Darwin-focused file intercepts `mach_vm_allocate` and `mach_vm_deallocate` so user-space Mach VM operations do not allocate over TSan shadow memory and so successful mappings/unmappings update TSan shadow state.

## Important APIs/Data Structures
The main APIs are `TSAN_INTERCEPTOR(kern_return_t, mach_vm_allocate, ...)` and `TSAN_INTERCEPTOR(kern_return_t, mach_vm_deallocate, ...)`. The helper `intersects_with_shadow` uses `IsAppMem` to reject fixed allocations that overlap non-application address space. It treats `VM_FLAGS_ANYWHERE` as safe because the kernel chooses the address.

## Control Flow
`mach_vm_allocate` enters a scoped interceptor, bypasses TSan handling for non-current tasks, rejects fixed allocations whose requested range intersects shadow/non-app memory with `KERN_NO_SPACE`, then calls the real function. On success, it calls `MemoryRangeImitateWriteOrResetRange` for the allocated range. `mach_vm_deallocate` similarly bypasses non-current tasks, calls the real deallocator, and on success calls `UnmapShadow` for the range.

## Dependencies
It depends on the interception layer, `tsan_interceptors.h`, `tsan_platform.h`, and `<mach/mach.h>`. Runtime dependencies include `mach_task_self`, `IsAppMem`, `MemoryRangeImitateWriteOrResetRange`, and `UnmapShadow`.

## Integration Points
This file integrates Darwin VM APIs with the same memory lifecycle model used by POSIX `mmap` and `munmap` interceptors. It protects the TSan address-space layout and keeps shadow memory consistent when code bypasses libc allocation APIs and directly manipulates Mach VM.

## Risks
Address arithmetic on `address + size - 1` depends on nonzero sizes and no wraparound from callers. Incorrect filtering of non-current tasks could either miss needed tracking or mutate shadow for another task. Rejecting fixed mappings can alter program behavior but is necessary to preserve TSan's reserved memory ranges.

## Test/Build Signals
Build signal is Darwin availability of Mach VM APIs. Tests should exercise fixed and anywhere allocations, deallocation of current-task mappings, attempted mappings into shadow space, and non-current-task calls that must pass through untouched.
