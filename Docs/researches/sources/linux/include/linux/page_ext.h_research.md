# Research: sources/linux/include/linux/page_ext.h

## Purpose
Declares the page extension framework, which attaches optional metadata records to every page for debugging or accounting features.

## Important APIs/data structures
`struct page_ext` contains flags and client data area; `struct page_ext_operations` describes size, alignment, need/init callbacks, and shared flags. APIs allocate/initialize/free page ext storage, look up page/folio extensions, set/test/clear bits, and register operations.

## Control flow
At boot or memory hotplug, registered operations declare whether extra per-page storage is needed; the framework allocates aligned extension areas. Feature code looks up a page's extension and stores feature-specific metadata at its assigned offset.

## Dependencies
Depends on sparse memory/memblock or page allocation, memory hotplug, bitops, page/folio types, and optional clients such as page owner or idle tracking.

## Integration points
Integrates per-page debug/accounting features without permanently expanding `struct page` for all builds.

## Risks
Offsets and alignment must match every registered client. Lookups can fail when extensions are disabled or not initialized for a section, so callers must handle NULL.

## Test/build signals
Build signals include page extension clients compiling with their operations. Runtime signals include allocated page_ext sections, valid lookups for online memory, and correct cleanup on memory hot-remove.
