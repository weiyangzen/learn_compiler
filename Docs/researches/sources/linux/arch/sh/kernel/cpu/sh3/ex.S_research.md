# Research: sources/linux/arch/sh/kernel/cpu/sh3/ex.S

## Purpose
This file defines the SH-3/SH-4 exception-vector dispatch table. It is a static data table mapping exception offsets to handler entry symbols, with build-time fallback aliases for unsupported features.

## Important APIs/data structures
- Preprocessor aliases that redirect MMU, FPU, or KGDB-related handlers to `exception_error` when the corresponding config option is disabled.
- `exception_handling_table`: the exported vector table laid out in exception-code order.
- Handler symbols referenced include `tlb_miss_*`, `initial_page_write`, `address_error_*`, `fpu_error_trap_handler`, `system_call`, `nmi_trap_handler`, and `breakpoint_trap_handler`.

## Control flow
- There is no imperative code beyond static data emission.
- The table stores one handler address per architected exception slot, with `system_call` occupying the unconditional trap slot.
- The tail is padded to a 4 KiB boundary so farther exception slots can be patched later by `set_exception_table_evt()` or `set_exception_table_vec()`.

## Dependencies
- Depends on handler symbols supplied by `entry.S` and other trap/debug code.
- Build-time behavior depends on `CONFIG_MMU`, `CONFIG_SH_FPU`, and `CONFIG_KGDB`.
- Relies on SH exception hardware consuming the table at the expected layout.

## Integration points
- `exception_handling_table` is part of the architecture trap setup path.
- The fallback macros ensure unsupported subsystems still produce a complete table that routes to `exception_error`.
- Kernel trap-initialization code can later overwrite reserved slots.

## Risks
- A wrong table order would misroute hardware exceptions with little diagnostic help.
- Feature-gated aliases can hide missing handlers until runtime if configuration assumptions are wrong.
- Because the file is mostly static data, regressions tend to be catastrophic rather than localized.

## Test/build signals
- Build signal is successful resolution of every referenced handler symbol under each config combination.
- Runtime validation is working exception dispatch for syscalls, page faults, FPU traps, and debugger breakpoints.
- Trap-table corruption usually appears as jumps to the wrong handler or immediate fatal exceptions.

