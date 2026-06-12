# Research: sources/linux/arch/riscv/mm/Makefile

## Purpose
Defines which RISC-V MM source files are built, along with file-specific compiler/sanitizer flags for early memory-management code.

## Important APIs/data structures
- `obj-y` / `obj-*` entries for `init.o`, `cacheflush.o`, `context.o`, `fault.o`, `hugetlbpage.o`, `dma-noncoherent.o`, and `cache-ops.o`.
- File-specific flags such as `CFLAGS_init.o := -mcmodel=medany`, `KCOV_INSTRUMENT_init.o := n`, and KASAN/FTRACE removals.

## Control flow
- This is build metadata, not runtime code.
- MMU, HUGETLB, DMA noncoherent, cache-op, PTDUMP, KASAN, and memory-debug features determine which objects participate.
- `init.o` is treated specially because it runs before normal kernel memory assumptions are established.

## Dependencies
- Kbuild plus configuration symbols like `CONFIG_MMU`, `CONFIG_HUGETLB_PAGE`, `CONFIG_RISCV_DMA_NONCOHERENT`, and `CONFIG_RISCV_NONSTANDARD_CACHE_OPS`.

## Integration points
- Controls inclusion of the source files documented in this work item and their build-time instrumentation properties.

## Risks
- Incorrect flags on `init.o` can break early boot due to relocation/model assumptions.
- Omitting sanitizer/ftrace exclusions from low-level MM code can create recursive or pre-init failures.

## Test/build signals
- Primary signal is successful architecture MM object selection and early boot under different config combinations.
- Instrumentation changes should visibly affect whether KCOV/KASAN/FTRACE touch early MM objects.
