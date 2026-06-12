# Research: sources/linux/mm/damon/ops-common.h

## Purpose

`ops-common.h` declares shared helper APIs for DAMON operation implementations. It is the header counterpart to `ops-common.c` and lets vaddr, paddr, and DAMOS operation code reuse folio aging, scoring, filtering, and migration helpers.

## Important APIs/Data Structures

- `damon_get_folio()` obtains a referenced LRU folio for a PFN.
- `damon_ptep_mkold()` and `damon_pmdp_mkold()` clear accessed/young state from page-table entries.
- `damon_folio_mkold()` and `damon_folio_young()` operate at folio granularity through reverse mappings or idle state.
- `damon_cold_score()` and `damon_hot_score()` score a region for quota prioritization.
- `damos_folio_filter_match()` evaluates an operation-level filter against a folio.
- `damon_migrate_pages()` migrates a list of folios to a target NUMA node.
- `damos_ops_has_filter()` reports whether a scheme has operation-level filters.

## Control Flow

The header itself has no runtime logic. It exposes a common contract: operation backends include the header, call these helpers while sampling or applying DAMOS actions, and rely on `ops-common.c` for implementation.

## Dependencies

The header depends on `linux/damon.h` for DAMON context, region, scheme, and filter types. Callers must include it only in kernel MM code that has access to page-table, folio, and DAMON definitions supplied by the implementation.

## Integration Points

The DAMON Makefile builds `ops-common.o` when virtual or physical address operations are enabled. Backend sources include this header to avoid duplicating low-level folio and page-table access behavior.

## Risks

The declarations expose helpers with side effects, especially aging and young-filter helpers that clear accessed state. Callers must hold or obtain the right references and only pass folios/lists prepared according to each helper contract. Header/API drift with `ops-common.c` would break DAMON backends at build time.

## Test/Build Signals

Build signals include successful compilation of vaddr and paddr backends against these declarations. Runtime signals are indirect: access sampling works, filters behave consistently across backends, and DAMON migration actions return plausible migrated counts without leaking folio references.
