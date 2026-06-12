# Research: sources/linux/arch/powerpc/include/asm/head-64.h

## Purpose
Defines assembler macros for laying out the 64-bit PowerPC kernel head and other fixed-location boot sections. It is a compile-time and link-time layout tool, not a runtime API.

## Important APIs/Data Structures
- Section helpers: `OPEN_FIXED_SECTION`, `USE_FIXED_SECTION`, `CLOSE_FIXED_SECTION`, `ZERO_FIXED_SECTION`, and `OPEN_TEXT_SECTION`.
- Entry-placement helpers: `FIXED_SECTION_ENTRY_BEGIN`, `FIXED_SECTION_ENTRY_BEGIN_LOCATION`, and `FIXED_SECTION_ENTRY_END_LOCATION`.
- Address helpers: `DEFINE_FIXED_SYMBOL`, `FIXED_SYMBOL_ABS_ADDR`, and `ABS_ADDR`.

## Control Flow
- Assembly files open a named fixed section, emit entries in that section, and close it with a length check.
- Location-specific macros enforce alignment, bounds, and fixed offsets at assembly time.
- Text opening optionally inserts a linker-stub catch section to keep early text addresses predictable.

## Dependencies
- Depends on `asm/cache.h` and on linker-script coordination documented in `arch/powerpc/kernel/vmlinux.lds.S`.
- The comments explicitly reference `arch/powerpc/tools/head_check.sh` as a validation companion.

## Integration Points
- Used by early boot assembly, exception-vector placement, and any other code that must live at architecturally fixed addresses.
- Linker scripts must define corresponding placements for every fixed section opened through these macros.

## Risks
- A mismatched section length or location produces `.org backwards` errors or early boot crashes.
- Linker stubs placed ahead of `start_text` break absolute-address calculations.
- The macros assume strict ordering between source emission and linker placement.

## Test/Build Signals
- Strong build-time diagnostics are built in through assembler `.error` checks and section-size assertions.
- Additional validation is expected from `head_check.sh`.
- Runtime failures show up as very early boot hangs or exception-vector misbehavior.
