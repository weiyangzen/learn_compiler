# Research: sources/linux/mm/ptdump.c

## Purpose

`ptdump.c` provides generic page-table dump walking support and a debugfs entry for checking writable-executable kernel mappings. It abstracts page-table traversal callbacks that feed architecture-specific `ptdump_state` reporting functions.

## Important APIs and Data Structures

- Public walker: `ptdump_walk_pgd(struct ptdump_state *st, struct mm_struct *mm, pgd_t *pgd)`.
- Walk callbacks: `ptdump_pgd_entry()`, `ptdump_p4d_entry()`, `ptdump_pud_entry()`, `ptdump_pmd_entry()`, `ptdump_pte_entry()`, and `ptdump_hole()`.
- `ptdump_ops` is the `struct mm_walk_ops` callback table.
- Debugfs support: `check_wx_show()`, `DEFINE_SHOW_ATTRIBUTE(check_wx)`, and `ptdump_debugfs_init()`.
- KASAN shortcut helper: `note_kasan_page_table()` when generic or software-tag KASAN is enabled.

## Control Flow

`ptdump_walk_pgd()` obtains the online-memory guard, takes the target `mmap_write_lock()`, iterates each configured `ptdump_range`, and calls `walk_page_range_debug()` with `ptdump_ops`. After walking all ranges, it unlocks and calls `st->note_page_flush()` to emit the last accumulated range.

Each level callback reads the page-table entry with the matching `p?dp_get()` helper, optionally updates effective protection through a callback in `ptdump_state`, and reports leaf entries through the matching `note_page_*()` callback. If a leaf is found, the walk action is set to `ACTION_CONTINUE` to avoid descending further.

`ptdump_hole()` reports synthetic zero entries at the appropriate depth for unmapped ranges. Under KASAN, early shadow tables can be recognized and summarized as a single PTE note to avoid very slow walks through repetitive shadow mappings.

The debugfs initializer creates `check_wx_pages`; reading it calls `ptdump_check_wx()` and prints `SUCCESS` or `FAILED`.

## Dependencies

The file depends on the generic pagewalk API, debugfs, `linux/ptdump.h`, KASAN globals, and `internal.h`. It expects `struct ptdump_state` callbacks to be provided by architecture-specific page-table dump code.

## Integration Points

Architecture-specific dump code supplies the ranges and note/effective-protection callbacks. Kernel debug users consume the debugfs `check_wx_pages` file. W+X validation integrates through `ptdump_check_wx()`. Memory hotplug synchronization is represented by `get_online_mems()` and `put_online_mems()` around the walk.

## Risks

The walker takes `mmap_write_lock()` while traversing kernel page tables, so long walks can be expensive. Without the KASAN shortcut, KASAN shadow mappings can make dump or W+X checks extremely slow. Callback correctness is architecture-dependent: wrong leaf detection or protection propagation can misreport mappings. Debugfs creation failure is not checked because the entry is diagnostic.

## Test and Build Signals

Build signals include `CONFIG_PGTABLE_LEVELS`, KASAN mode, debugfs availability, and architecture definitions of leaf and note callbacks. Runtime validation can read `check_wx_pages`, compare dump output across page-table levels, and verify KASAN-enabled builds complete W+X checks promptly.
