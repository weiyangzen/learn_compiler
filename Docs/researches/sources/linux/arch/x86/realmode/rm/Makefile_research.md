# Research: sources/linux/arch/x86/realmode/rm/Makefile

## Purpose
- Defines how `sources/linux/arch/x86/realmode/rm/Makefile` contributes objects, generated files, or host tools to the x86 build.

## Important APIs/Data Structures
- Key local symbols: always-y :=, wakeup-objs :=, wakeup-objs +=, realmode-y +=, realmode-$(CONFIG_ACPI_SLEEP) +=, targets +=, REALMODE_OBJS =, sed-pasyms :=, quiet_cmd_pasyms =, LDFLAGS_realmode.elf :=

## Control Flow
- Build flow is declarative: variables and target rules decide which objects or generated artifacts are emitted.
- Conditional or generated-file flow appears in: quiet_cmd_pasyms = PASYMS  $@; cmd_pasyms = $(NM) $(real-prereqs) | sed $(sed-pasyms) | sort | uniq > $@; $(call if_changed,pasyms); $(call if_changed,ld)

## Dependencies
- Depends on build tools or subdirectories referenced in rules such as: cmd_relocs = arch/x86/tools/relocs --realmode $< > $@

## Integration Points
- Integrates with the x86 boot/real-mode trampoline path and generated `realmode` binary artifacts.
- Its main integration surface is Kbuild variables, generated targets, and subdirectory inclusion.

## Risks
- Build-script regressions may silently drop objects, generate malformed intermediates, or skew architecture-specific validation output.

## Test/Build Signals
- Build signals are explicit in variables/targets such as: always-y := realmode.bin realmode.relocs; targets	+= $(realmode-y); targets += pasyms.h; targets += realmode.lds; targets += realmode.elf; targets += realmode.bin
