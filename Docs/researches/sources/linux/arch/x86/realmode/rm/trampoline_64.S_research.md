# Research: sources/linux/arch/x86/realmode/rm/trampoline_64.S

## Purpose
- Supplies architecture-specific assembly needed for low-level x86 control transfer, state save/restore, or binary layout.

## Important APIs/Data Structures
- Key local symbols: .Lswitch_to_protected, no_longmode, .Ldone, .Lwrite_efer, .Ldone_efer, .L_switch_paging, SYM_CODE_START(trampoline_start), SYM_CODE_START(sev_es_trampoline_start), SYM_CODE_START(startup_32), SYM_CODE_START(pa_trampoline_compat)
- Exposed or relied-on interfaces are informed by includes such as: linux/linkage.h, asm/pgtable_types.h, asm/page_types.h, asm/msr.h, asm/segment.h, asm/processor-flags.h, asm/realmode.h, realmode.h

## Control Flow
- Assembly flow transfers among labels such as: .Lswitch_to_protected, no_longmode, .Ldone, .Lwrite_efer, .Ldone_efer, .L_switch_paging

## Dependencies
- Direct includes: linux/linkage.h, asm/pgtable_types.h, asm/page_types.h, asm/msr.h, asm/segment.h, asm/processor-flags.h, asm/realmode.h, realmode.h

## Integration Points
- Integrates with the x86 boot/real-mode trampoline path and generated `realmode` binary artifacts.
- Its integration surface is symbol-level linkage from adjacent C/assembly code and the final linked image layout.

## Risks
- Low-level layout or register-state mistakes can fail early boot, CPU bring-up, or virtualization transitions in ways that are hard to debug.

## Test/Build Signals
- Compile-time gating references config symbols such as: CONFIG_AMD_MEM_ENCRYPT
