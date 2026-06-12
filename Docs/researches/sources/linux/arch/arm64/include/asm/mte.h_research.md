# Research: sources/linux/arch/arm64/include/asm/mte.h

## Purpose
Declares the main arm64 Memory Tagging Extension kernel API for page tag storage, copy/save/restore operations, page and hugetlb tagging state, task switch support, and asynchronous fault checks.

## Important APIs/Data Structures
Important interfaces are tag-copy/save/restore functions such as `mte_copy_tags_from_user()`, `mte_save_tags()`, `mte_restore_tags()`, storage alloc/free helpers, page-state helpers `set_page_mte_tagged()`, `page_mte_tagged()`, `try_page_mte_tagging()`, hugetlb variants, task/CPU hooks like `mte_thread_switch()`, `mte_cpu_setup()`, `mte_suspend_enter/exit()`, control syscalls `set_mte_ctrl()` and `get_mte_ctrl()`, ptrace support, `mte_probe_user_range()`, `mte_disable_tco_entry()`, and `mte_check_tfsr_entry/exit()`.

## Control Flow
The header starts with the function declarations for tag storage movement, then defines the locking protocol around page tagging using `PG_mte_lock` and `PG_mte_tagged`. Pages transition once from untagged to tagged, with barriers ensuring tag writes become visible before the flag is published. Later helpers manage hugetlb equivalents, entry-time TCO re-enablement, and asynchronous fault synchronization by checking `TFSR_EL1` on entry and exit when KASAN HW tags and async/asymmetric modes are active.

## Dependencies
Depends on MTE definitions, page flags, KASAN enablement, `asm/pgtable-types.h`, task state, and optional MTE/KASAN/HUGETLB configs.

## Integration Points
This is the central arch API behind arm64 MTE userspace support, KASAN HW tags, page allocator tagging, ptrace tag access, and task context switching of userspace tag controls.

## Risks
Page-tag state publication is concurrency-sensitive, and TCO/TFSR handling directly affects whether tag faults are observed or lost. Since tags are user-visible state under ptrace and memory management, mistakes can lead to silent data exposure or missing bug reports.

## Test/Build Signals
Signals include successful MTE userspace selftests, correct ptrace tag copying, stable tagging across swap and suspend, and KASAN HW-tags fault delivery in the configured mode.
