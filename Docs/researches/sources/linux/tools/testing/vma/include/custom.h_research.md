# Research: sources/linux/tools/testing/vma/include/custom.h

## Purpose
Provides VMA-test-specific replacements for kernel MM helpers and constants not needed in userspace.

## Important APIs/Data Structures
Defines `mmap_min_addr`, `dac_mmap_min_addr`, `TASK_SIZE`, `pr_warn_once`, `struct anon_vma`, and stubs such as `unlink_anon_vmas()`, `vma_start_write()`, `anon_vma_clone()`, `anon_vma_prepare()`, `vma_lock_init()`, and `vma_kernel_pagesize()`.

## Control Flow
Kernel VMA code included in the harness calls these helpers during merge/map tests; the stubs either return success, update minimal state, or do nothing where the userspace harness does not model full kernel behavior.

## Dependencies
Depends on VMA structures from `dup.h`/`stubs.h` and shared kernel compatibility definitions.

## Integration Points
Bridges real `mm/vma*.c` code to the simplified userspace VMA model.

## Risks
Stubbed behavior may skip locking, anon-vma, and page-size details that matter for full-kernel semantics.

## Test/Build Signals
VMA harness build and merge/mmap tests passing indicate these replacements cover current code paths.
