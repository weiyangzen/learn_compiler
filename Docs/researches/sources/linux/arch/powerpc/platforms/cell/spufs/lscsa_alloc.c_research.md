# Research: sources/linux/arch/powerpc/platforms/cell/spufs/lscsa_alloc.c

## Purpose
- Allocates and frees the local-store context save area (`struct spu_lscsa`) backing saved SPU state.
- Marks local-store pages reserved so userspace mappings to saved LS data are legal.

## Important APIs/Data Structures
- `spu_alloc_lscsa(struct spu_state *csa)`.
- `spu_free_lscsa(struct spu_state *csa)`.
- Operates on `csa->lscsa`, especially the `ls` byte array inside `struct spu_lscsa`.

## Control Flow
- Allocation uses `vzalloc(sizeof(*lscsa))`, stores the pointer in `csa->lscsa`, then iterates each local-store page and marks it `PageReserved`.
- Free clears the reserved bits page-by-page and `vfree()`s the allocation, with a null guard for already-empty state.

## Dependencies
- Depends on `struct spu_state` / `struct spu_lscsa` from `<asm/spu_csa.h>`.
- Uses VM helpers `vmalloc_to_page()`, `SetPageReserved()`, and `ClearPageReserved()`.

## Integration Points
- Declared in `spufs.h` and used by the lower-level CSA initialization routines (`spu_init_csa()`/`spu_fini_csa()`) referenced from `context.c`.
- `file.c` local-store mapping code relies on saved LS pages having mapping-friendly reservation state.

## Risks
- Page-reserved manipulation is architecture-sensitive and easy to get wrong if the LS size or allocation model changes.
- Forgetting to clear reserved bits before free would leak odd page state into the VM.

## Test/Build Signals
- Built into `spufs.o`.
- Correct behavior is indirectly visible when saved contexts expose `mem` via mmap without faulting on the backing `vmalloc` pages.
