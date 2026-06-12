# Research: sources/linux/include/linux/highmem.h

## Purpose
This public highmem header documents and exposes kernel page/folio mapping, zeroing, copying, and memory helper APIs that work across highmem and direct-map architectures.

## Important APIs/Data Structures
It exposes `kmap`, `kunmap`, `kmap_local_page`, `kmap_local_folio`, `kmap_atomic`, high page counters, clear/copy user highpage helpers, zeroing helpers, `memcpy_page`, `memcpy_folio`, `memcpy_from/to_page`, `memcpy_from/to_folio`, `folio_zero_tail`, and `folio_fill_tail`.

## Control Flow
Callers map pages or folios into kernel virtual address space, operate on the temporary address, flush caches when needed, and unmap in reverse order for nested local mappings. Folio helpers chunk operations at page boundaries when partial kmap is required.

## Dependencies
It includes core MM, filesystem, cache flush, KMSAN, uaccess, hardirq, and `highmem-internal.h`.

## Integration Points
It is used throughout filesystems, page cache, block I/O, networking, and memory-management code that must access page contents without assuming direct mappings.

## Risks
Local mapping lifetime is caller-context limited and stack ordered. Offset/length checks rely on `VM_BUG_ON`, cache flushes must not be skipped, and deprecated atomic mappings should not be used in new code.

## Test/Build Signals
Build on highmem and non-highmem targets. Runtime signals include page-cache copy/zero tests, large folio tests, KMSAN metadata propagation, machine-check copy fallback, and cache-coherent user page mappings.
