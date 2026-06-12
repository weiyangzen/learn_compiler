# Research: sources/linux/arch/arc/kernel/unwind.c

## Purpose
Implements ARC's DWARF2-based kernel unwinder, including core unwind-table registration, `.eh_frame` header construction, CFI interpretation, and frame-to-frame register recovery.

## Important APIs/Data Structures
- `struct unwind_table` tracks core/init address coverage, raw unwind sections, optional synthesized headers, and module linkage.
- `struct unwind_state` models current CFA rules, register rules, CFI parser state, and remember/restore stacks.
- Public APIs are `arc_unwind_init()`, `unwind_add_table()`, `unwind_remove_table()`, and `arc_unwind()`.
- Parser helpers include `get_uleb128()`, `get_sleb128()`, `read_pointer()`, `fde_pointer_type()`, and `processCFI()`.

## Control Flow
- Early boot seeds `root_table` from linker-provided `__start_unwind`/`__end_unwind`, then synthesizes an `.eh_frame_hdr` if needed.
- Module registration builds a per-module table, synthesizes a searchable header, and links it into the global list.
- `arc_unwind()` locates the table covering the current PC, finds the FDE via header binary search or linear parsing, processes CIE/FDE CFI into `struct unwind_state`, computes the CFA, then reconstructs the previous frame's saved registers and return PC.

## Dependencies
- Relies on linker placement of `.eh_frame` from `vmlinux.lds.S`.
- Uses memblock early allocation, kmalloc for module tables, `sort()` for header entries, and optional `__get_user()` for indirect pointer forms.
- Consumed by `stacktrace.c` through `arc_unwind()`.

## Integration Points
- Kernel and module loaders feed unwind sections into this file.
- Exception/debugging paths use it indirectly through stack-trace helpers.
- The file bridges architecture register layout (`UNW_REGISTER_INFO`, `struct unwind_frame_info`) with generic DWARF CFI semantics.

## Risks
- Extremely metadata-sensitive: malformed FDE/CIE content can panic during header synthesis or make unwinds fail.
- The implementation supports only the subset of DWARF operations needed by the kernel; unsupported expressions remain explicit limitations.
- Table removal/linking is only lightly synchronized, and comments already note SMP caveats in unlink handling.

## Test/Build Signals
- Requires `CONFIG_ARC_DW2_UNWIND` and correct `.eh_frame` retention by the linker script.
- Good runtime signals are stable backtraces for kernel faults, sleeping tasks, and module code.
- Header-generation failures intentionally panic with `"Dwarf FDE parsing errors"`, making bad unwind metadata visible early.
