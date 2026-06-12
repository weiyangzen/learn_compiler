# Research: sources/linux/arch/s390/boot/head.S

## Purpose
This is the low-level s390 boot entry assembly. It defines the IPL-visible image layout, handles multiple IPL styles, loads optional parameter and initrd data through CCW I/O when required, and transfers control into the C-based boot path.

## Important APIs/Data Structures
Important symbols are ipl_start, startup, startup_normal, and startup_pgm_check_handler, plus the in-image loader subroutines and the EP string markers used by external tooling. The file also depends on the parmarea layout and on the IPL lowcore/PSW conventions defined for s390 booting.

## Control Flow
Execution begins at ipl_start: it switches to ESA/64-bit mode, optionally uses the subchannel ID to continue IPL loading, reads a parameter file and ramdisk in chunks, skips HDR/EOF control records, optionally resets the VM reader, and then branches to startup. Later in the file the normal startup path is entered, the kdump-specific assembly from head_kdump.S is included, and a local program-check handler path is exposed.

## Dependencies
It depends on lowcore offsets, PSW and page constants, SCLP-related headers, boot.h constants, and the static .ipldata constructed in ipl_data.c. It also includes head_kdump.S directly, making that file a textual dependency.

## Integration Points
The linker script uses startup as the image entry point, while the IPL block and lowcore data in ipl_data.c depend on the control-transfer targets defined here. startup.c only runs after this file has established the machine mode and loaded any external parameter or initrd payloads.

## Risks
This code is tightly coupled to hardware boot protocol and absolute addresses. Small mistakes in PSW values, CCW programming, lowcore fields, or loader offsets can make the image non-bootable long before higher-level diagnostics exist.

## Test/Build Signals
There are no unit tests; the practical signal is whether the s390 boot image links with the expected entry symbols and whether real or emulated IPL reaches startup_kernel. The presence of explicit EP markers and structured .ipldata also serves as a format-compatibility signal for external boot tooling.
