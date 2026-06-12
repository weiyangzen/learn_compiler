# Research: sources/linux/arch/x86/boot/header.S

## Purpose
Defines the x86 boot header, setup protocol fields, and optional PE/COFF wrapper for EFI boot. It is the binary contract that bootloaders read and populate before control reaches the setup code or compressed kernel.

## Important APIs/Data Structures
- PE/COFF labels such as `pe_header`, `coff_header`, `optional_header`, and `section_table` describe EFI-visible image metadata when EFI stub support is enabled.
- Boot protocol labels starting at `hdr`, `_start`, `loadflags`, `code32_start`, `cmd_line_ptr`, and later fields export the Linux boot protocol header.
- Constants like `setup_move_size`, `kernel_alignment`, `relocatable_kernel`, and `xloadflags` advertise loader and kernel capabilities.

## Control Flow
The file first emits an MZ/PE wrapper when EFI stub support is configured, including optional mixed-mode and SBAT sections. It then defines the legacy and modern Linux boot header fields in the `.header` section, placing `_start` at the protocol-mandated offset and filling in defaults that bootloaders may override. Later labels describe setup sizing, load addresses, initrd limits, relocatability, xloadflags, and the physical layout assumptions used by the setup and compressed-kernel code.

## Dependencies
Depends on boot protocol headers, PE definitions, and generated offsets such as `zoffset.h` and `voffset.h`. Several comments explicitly require synchronization with decompressor analysis in `misc.c` and related layout code.

## Integration Points
This file is the handshake surface between firmware/bootloaders and the Linux x86 boot path. `main.c`, `copy_boot_params`, EFI loaders, and decompressor layout code all rely on its field ordering and symbol values.

## Risks
Small binary-layout mistakes here can make the kernel unbootable across many bootloaders, even if the rest of the code is correct. The file also mixes PE image layout, legacy BIOS protocol, and setup metadata, so changes must preserve multiple external contracts simultaneously.

## Test/Build Signals
Build signal is that the final image has a valid Linux boot header and, when configured, a valid PE/COFF wrapper. Runtime signal is simply that bootloaders can load the image and hand control to setup with the expected fields populated.
