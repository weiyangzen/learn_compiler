# Research: sources/linux/include/linux/bvec.h

## Purpose
Defines block-vector memory ranges and iterator helpers for walking page-backed I/O segments, including multi-page and single-page views.

## Important APIs/Data Structures
`struct bio_vec` records a page, byte length, and page offset. `struct bvec_iter` tracks sector, remaining size, vector index, and completed bytes. `struct bvec_iter_all` supports full expansion across pages. Helpers initialize from page/folio/virtual address, advance iterators, map/copy/zero vectors, and get virtual or physical addresses.

## Control Flow
Iteration macros compute the current segment, yield a `bio_vec`, and advance by that segment length. `bvec_iter_advance()` validates bounds and moves across vector entries; `bvec_advance()` splits multi-page ranges into page-sized pieces.

## Dependencies
Includes highmem, bug, errno, limits, minmax, and types headers.

## Integration Points
Used by bio/block I/O paths, filesystem I/O, network storage, and any code that copies or maps page-backed I/O segments.

## Risks
Single-page helpers must not receive multi-page bvecs. `bvec_virt()` warns on highmem pages. Advancing past `bi_size` truncates the iterator and signals failure.

## Test/Build Signals
Tests should cover page boundary splits, multi-page ranges, zero-length completion, highmem-safe mapping, copy helpers, and invalid advance warnings.
