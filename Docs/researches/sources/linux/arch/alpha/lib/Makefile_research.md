# Research: sources/linux/arch/alpha/lib/Makefile

## Purpose
Defines the Alpha architecture library object set and selects optimized EV6/EV67 implementations for memory, checksum, string, and division routines.

## Important APIs/Data Structures
- Feature-selection variables: `ev6-$(CONFIG_ALPHA_EV6)`, `ev67-$(CONFIG_ALPHA_EV67)`.
- Build list: `lib-y` containing division helpers, delay, memory/string routines, checksum code, FP register helpers, SRM helpers, and bit operations.
- Per-object assembler flags: `AFLAGS___divqu.o`, `AFLAGS___remqu.o`, `AFLAGS___divlu.o`, `AFLAGS___remlu.o`.

## Control Flow
Kbuild evaluates `CONFIG_ALPHA_EV6` and `CONFIG_ALPHA_EV67` to prefix certain object names with `ev6-` or `ev67-`. The `lib-y` list then determines which objects are archived into the Alpha arch library. A dedicated pattern rule builds the four division entry objects from one source file, passing `-DDIV`, `-DREM`, and `-DINTSIZE` variants as needed.

## Dependencies
- Kbuild variables and rules such as `if_changed_rule` and `as_o_S`.
- Source files in the same directory, notably generic and EV6 `divide.S`, `memcpy`, `memset`, `copy_user`, `clear_user`, and checksum routines.

## Integration Points
- Produces the Alpha arch library linked into the kernel.
- Decides whether callers get generic or EV6/EV67-tuned routines without changing source-level call sites.

## Risks
- Config-based object substitution means behavior and performance differ materially by CPU target.
- The shared division-source build is macro-driven; wrong assembler flags would silently produce incorrect ABI helpers.
- Object selection here directly affects core routines like `memcpy` and `__copy_user`, so small Makefile mistakes have broad blast radius.

## Test/Build Signals
- Build output should include EV6/EV67 object names only when the corresponding configs are enabled.
- Link success depends on the expected exported symbols being present from the selected variants.
