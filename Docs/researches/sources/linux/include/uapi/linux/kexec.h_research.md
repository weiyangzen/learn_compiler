# Research: sources/linux/include/uapi/linux/kexec.h

## Purpose
`kexec.h` defines UAPI constants and structures for loading a replacement kernel image and describing kexec file-load segments and flags.

## Important APIs/Data Structures
The header defines kexec segment limits, architecture flag masks and architecture identifiers, load flags such as `KEXEC_ON_CRASH`, `KEXEC_PRESERVE_CONTEXT`, `KEXEC_UPDATE_ELFCOREHDR`, and file-load flags such as `KEXEC_FILE_UNLOAD`, `KEXEC_FILE_ON_CRASH`, `KEXEC_FILE_NO_INITRAMFS`, and `KEXEC_FILE_DEBUG`. `struct kexec_segment` describes a source buffer, buffer size, destination memory address, and destination size.

## Control Flow
User space prepares one or more `kexec_segment` entries, selects architecture and load flags, and invokes kexec load syscalls. For file-based loading, it passes file descriptors and file flags through the syscall interface outside this header. On reboot or crash, the kernel transfers control to the loaded image.

## Dependencies
The header includes `<linux/types.h>` for fixed-width and pointer-sized UAPI types.

## Integration Points
It integrates with `kexec_load`, `kexec_file_load`, crash dump capture, architecture-specific boot protocols, initramfs loading, and tools such as kexec-tools.

## Risks
Incorrect segment addresses or sizes can prevent booting the replacement kernel. Crash-kernel flags have different constraints from normal kexec. Architecture flag encoding must match the target kernel image, and secure-boot or lockdown policy may restrict file loading.

## Test/Build Signals
Build tests should compile kexec-tools-style segment setup. Runtime signals include successful dry-run or load where permitted, expected permission errors without privileges, and crash-kernel validation in controlled environments.
