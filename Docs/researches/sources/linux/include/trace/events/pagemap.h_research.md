# Research: sources/linux/include/trace/events/pagemap.h

## Purpose
Defines the `pagemap` trace system for LRU insertion and activation of folios/pages.

## Important APIs/Data Structures
`mm_lru_insertion` and `mm_lru_activate` record page/folio identity, PFN, flags, order or page count, and LRU-related state.

## Control Flow
Memory-management call sites emit events when pages enter or are activated on LRU lists. Assignments snapshot the page flags and indexing information used to diagnose reclaim behavior.

## Dependencies
Includes `linux/tracepoint.h` and `linux/mm.h`.

## Integration Points
The events feed page-cache and reclaim analysis by showing how memory enters active/inactive LRU paths under the `pagemap` namespace.

## Risks
LRU activity is frequent, so tracing can be expensive. PFNs and flags reveal memory layout. Folio-size interpretation must match the current folio/page representation.

## Test/Build Signals
Build catches page/mm type mismatches. Runtime signals are insertion/activation traces under file-cache or memory-pressure workloads.
