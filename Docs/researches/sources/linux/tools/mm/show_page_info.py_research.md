# Research: sources/linux/tools/mm/show_page_info.py

## Purpose
`show_page_info.py` is a drgn script that resolves a process virtual address to a `struct page` and prints detailed page, VMA, compound-page, and memory-cgroup state.

## Important APIs/Data Structures
Key functions are `format_page_data(page)`, `get_memcg_info(page)`, `show_page_state(page, addr, mm, pid, task)`, and `main()`. It uses drgn `Object`, `FaultError`, `PlatformFlags`, `cast`, Linux helpers such as `find_task()`, `follow_page()`, `decode_page_flags()`, `page_to_pfn()`, `vma_find()`, and cgroup helpers `cgroup_name()`/`cgroup_path()`.

## Control Flow
`main()` parses `PID` and hex `VADDR`, resolves the task with `find_task()`, gets `task.mm`, calls `follow_page()`, and either exits for an unmapped address or delegates to `show_page_state()`. The display routine prints raw struct-page words, derived PFN/physical/virtual addresses, counters, mapping and cgroup information, VMA boundaries, and compound/slab annotations.

## Dependencies
It requires execution under drgn against a live kernel or dump with suitable symbols, plus drgn Linux helper modules. It assumes kernel fields such as `page.memcg_data`, `_refcount`, `_mapcount`, `__folio_index`, and memcg constants are available.

## Integration Points
The script complements compiled `tools/mm` utilities by using drgn's kernel introspection rather than procfs summaries. It is useful when a developer has a specific process address and needs a rich per-page view.

## Risks
Kernel structure changes can break field access. Some memcg decoding paths are best-effort and return `"unknown"` on faults or unexpected layouts. `prog` is provided by drgn, so running as plain Python will fail.

## Test/Build Signals
Run with `drgn sources/linux/tools/mm/show_page_info.py <pid> <hex-vaddr>` or via its shebang in a configured drgn environment. Positive signal is a page report; invalid hex, missing task access, or unmapped address exits with an explanatory error.
