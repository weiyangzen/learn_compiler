# Research: sources/linux/arch/powerpc/include/asm/bug.h

## Purpose
Defines PowerPC BUG/WARN trap machinery, bug-table emission, and a few exception/fatal-path prototypes. It maps generic kernel assertions onto PowerPC trap instructions and metadata tables.

## Important APIs/Data Structures
Important APIs/macros are `EMIT_BUG_ENTRY`, `_EMIT_BUG_ENTRY`, `BUG_ENTRY`, `BUG()`, `BUG_ON()`, `WARN_ON()`, `EMIT_WARN_ENTRY`, and the exception-related prototypes `hash__do_page_fault()`, `bad_page_fault()`, `_exception()`, `_exception_pkey()`, `die()`, and `die_mce()`.

## Control Flow
Assembler and C builds each get separate bug-table emission macros. Under `CONFIG_BUG`, trap instructions such as `twi 31,0,0` or `PPC_TLNEI` are emitted alongside `__bug_table` metadata; verbose builds also store file and line information. Without `CONFIG_BUG`, the emit macros collapse to no-ops.

## Dependencies
Depends on `asm-compat.h`, generated asm offsets for assembler mode, generic bug infrastructure, and config symbols like `CONFIG_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, and `CONFIG_PPC64`.

## Integration Points
Integrated with assertion sites across the kernel, exception unwinding, and tooling that inspects bug tables. The additional prototypes also tie this header into PowerPC exception and fatal-error handling.

## Risks
Trap encoding or bug-table layout mistakes can break debugging, panic diagnosis, or assertion behavior system-wide. Because the file serves both assembly and C, drift between the two representations is another concern.

## Test/Build Signals
Build signals are successful generation of bug tables and clean compilation of assert-heavy code. Runtime signals are correct BUG/WARN trap behavior, readable reports, and proper once/taint semantics.
