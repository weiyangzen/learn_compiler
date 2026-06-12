# Research: sources/linux/arch/x86/boot/compressed/Makefile

## Purpose
This Makefile builds the compressed x86 kernel payload, including decompressor entry code, optional EFI/KASLR/encryption helpers, relocation metadata, and the final compressed `vmlinux.bin.*` blob wrapped into `piggy.S`.

## Important APIs/Data Structures
- Core object list: `vmlinux-objs-y`.
- Optional object groups depend on symbols such as `CONFIG_EARLY_PRINTK`, `CONFIG_RANDOMIZE_BASE`, `CONFIG_ACPI`, `CONFIG_EFI`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_INTEL_TDX_GUEST`, and `CONFIG_UNACCEPTED_MEMORY`.
- Generated outputs include `../voffset.h`, `vmlinux`, `vmlinux.bin`, `vmlinux.relocs`, compressed `vmlinux.bin.<algo>`, and `piggy.S`.
- Host tool: `mkpiggy`.

## Control Flow
- The file first establishes freestanding PIE-oriented compiler and linker flags suitable for a relocatable decompressor.
- It generates `voffset.h` from the linked decompressor image for use by adjacent sources.
- It links the decompressor `vmlinux`, objcopies a stripped binary, optionally extracts relocation data, compresses the payload with the selected algorithm, and converts the result into `piggy.S`.
- Optional libraries, notably the EFI stub library, are force-linked when relevant configuration is enabled.

## Dependencies
- Depends on exported `BITS`/`UTS_MACHINE`, toolchain capability probes, and many Kconfig symbols.
- Pulls in external helper binaries such as `arch/x86/tools/relocs`.
- Uses generated includes like `include/linux/hidden.h` and may add out-of-tree include paths for SEV VC handling.

## Integration Points
- `boot/Makefile` consumes `compressed/vmlinux` and `vmlinux.bin`.
- Entry assembly files `head_32.S` and `head_64.S`, as well as helpers like `kaslr.o`, `efi.o`, `acpi.o`, `ident_map_64.o`, and `mem.o`, are selected here.
- The resulting `piggy.S` is part of the final decompressor link.

## Risks
- The decompressor has stricter constraints than normal kernel code, so ordinary compiler-flag changes can be unsafe here.
- Object inclusion is highly config-sensitive; missing one optional object can break a specific boot mode only.
- Relocation and compression steps are opaque post-processing phases where failures may not look like ordinary compiler errors.

## Test/Build Signals
- Successful generation of `compressed/vmlinux`, `vmlinux.bin`, `vmlinux.relocs`, and `piggy.S` is the direct build signal.
- Switching compression algorithms through config should change the selected `suffix-y` path while preserving a valid final `bzImage`.
