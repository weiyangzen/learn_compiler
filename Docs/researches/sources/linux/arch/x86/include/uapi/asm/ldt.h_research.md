# Research: sources/linux/arch/x86/include/uapi/asm/ldt.h

## Purpose
Defines the x86 userspace ABI for Local Descriptor Table entries and `modify_ldt` content encoding.

## Important APIs/Data Structures
The significant interfaces are `LDT_ENTRIES`, `LDT_ENTRY_SIZE`, `struct user_desc`, and the `MODIFY_LDT_CONTENTS_*` constants.

## Control Flow
Userspace passes `user_desc` payloads into LDT-related syscalls, and the kernel interprets the content type and flag bits to install or query segment descriptors.

## Dependencies
Standalone UAPI header.

## Integration Points
Used by thread-local storage setup, legacy segmentation use cases, and compatibility layers on x86.

## Risks
Segmentation ABI is subtle; bit-layout mistakes can break TLS, compat tasks, or security assumptions around descriptor privilege and present bits.

## Test/Build Signals
Build signal is availability to libc and tools using `modify_ldt`. Runtime signal is correct TLS or legacy segmentation behavior where still supported.
