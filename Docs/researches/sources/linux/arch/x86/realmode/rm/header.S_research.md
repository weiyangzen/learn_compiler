# Research: sources/linux/arch/x86/realmode/rm/header.S

## Purpose
- Supplies architecture-specific assembly needed for low-level x86 control transfer, state save/restore, or binary layout.

## Important APIs/Data Structures
- Exposed or relied-on interfaces are informed by includes such as: linux/linkage.h, asm/page_types.h, asm/segment.h, realmode.h

## Control Flow
- Control flow is encoded in assembly entry points, jumps, and calling conventions in this file.

## Dependencies
- Direct includes: linux/linkage.h, asm/page_types.h, asm/segment.h, realmode.h

## Integration Points
- Integrates with the x86 boot/real-mode trampoline path and generated `realmode` binary artifacts.
- Its integration surface is symbol-level linkage from adjacent C/assembly code and the final linked image layout.

## Risks
- Low-level layout or register-state mistakes can fail early boot, CPU bring-up, or virtualization transitions in ways that are hard to debug.

## Test/Build Signals
- Compile-time gating references config symbols such as: CONFIG_ACPI_SLEEP, CONFIG_AMD_MEM_ENCRYPT, CONFIG_X86_64
