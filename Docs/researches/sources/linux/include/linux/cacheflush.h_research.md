# Research: sources/linux/include/linux/cacheflush.h

## Purpose
Provides generic cache flush wrapper declarations and stubs around architecture-specific cacheflush support.

## Important APIs/Data Structures
Exposes `flush_dcache_folio()`, `flush_icache_pages()`, and the convenience macro `flush_icache_page()`.

## Control Flow
If the architecture implements data-cache page flushing, `flush_dcache_folio()` is declared unless already defined. Otherwise it is an empty inline. `flush_icache_pages()` similarly defaults to a no-op if the architecture does not define it.

## Dependencies
Includes `asm/cacheflush.h` and forward declares `struct folio`.

## Integration Points
Used by memory-management, filesystem, and executable mapping code that must keep data and instruction caches coherent across architectures.

## Risks
No-op defaults are only correct on coherent architectures. Architecture headers must accurately advertise cache maintenance requirements.

## Test/Build Signals
Architecture builds validate definitions. Runtime signals include correct execution after writing code pages and correct data visibility after page-cache operations.
