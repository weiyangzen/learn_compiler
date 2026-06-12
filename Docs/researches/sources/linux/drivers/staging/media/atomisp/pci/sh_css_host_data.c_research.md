# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_host_data.c

## Purpose
`sh_css_host_data.c` implements a small allocation wrapper for host-side data blobs that are later copied to CSS/ISP memory.

## Important APIs/Data Structures
The file implements `ia_css_host_data_allocate(size_t size)` and `ia_css_host_data_free(struct ia_css_host_data *me)`. The object stores a 32-bit `size` and an allocated `address` pointer inside `struct ia_css_host_data`.

## Control Flow
Allocation creates the wrapper with `kmalloc_obj()`, records the requested size as `uint32_t`, then allocates the payload with `kvmalloc()`. On payload allocation failure, the wrapper is freed. Freeing releases `address` with `kvfree()`, clears it, then frees the wrapper.

## Dependencies
The file includes `<linux/slab.h>`, `<ia_css_host_data.h>`, and `<sh_css_internal.h>`. It relies on local allocation helper macros such as `kmalloc_obj()` and uses vmalloc-capable memory for potentially large tables.

## Integration Points
`sh_css_params.c` uses `ia_css_host_data` as the intermediate representation for converted FPN, shading, and morph tables before storing them to HMM/DDR with `ia_css_params_store_ia_css_host_data()`.

## Risks
The requested `size_t` is truncated to `uint32_t` in `me->size`; extremely large requests would allocate one size but report another to copy routines. Callers must not use freed `address` pointers after `ia_css_host_data_free()`.

## Test/Build Signals
Build coverage comes from all parameter-conversion users. Runtime signals are successful allocation/free of shading, morph, and FPN host blobs, including failure unwinding when payload allocation fails.
