# Research: sources/linux/arch/arm/mach-omap2/pm-asm-offsets.c

## Purpose
Generates assembler-visible offsets and structure sizes for AM33xx/AM43xx PM SRAM data structures so low-level suspend assembly code can access C-defined layouts safely.

## Important APIs/Data Structures
- `main()` is a kbuild helper entry point, not a normal runtime function.
- Emits `DEFINE()` records for members of `struct am33xx_pm_sram_data` and `struct am33xx_pm_ro_sram_data`.
- Calls `ti_emif_asm_offsets()` to include EMIF SRAM offset definitions in the same generated output.

## Control Flow
- Build-time execution only.
- `main()` calls the EMIF helper, emits a set of offsets and sizes, inserts a blank separator, then exits.

## Dependencies
- Depends on kbuild’s offset-generation macros, `linux/platform_data/pm33xx.h`, and `linux/ti-emif-sram.h`.

## Integration Points
- Consumed by generated assembler include files used by low-level PM suspend/resume code for AM33xx/AM43xx.
- Keeps assembly and C layouts synchronized without hardcoding offsets in assembly sources.

## Risks
- Structural layout drift in the PM data structs requires regenerated offsets; stale generated artifacts would break suspend in subtle ways.
- Because this is build-only infrastructure, runtime failures may be far removed from the underlying offset mismatch.

## Test/Build Signals
- Primary signal is successful offset generation during kernel build.
- Runtime signal is functioning AM33xx/AM43xx low-level suspend/resume paths that rely on those offsets.
