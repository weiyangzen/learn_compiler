# Research: sources/linux/include/crypto/scatterwalk.h

## Purpose
This header provides scatterlist walking and copy helpers used by crypto algorithms to map, advance, flush, and copy data across SG lists.

## Important APIs and Data Structures
The functions operate on `struct scatter_walk` and `struct scatterlist`. Helpers start walks, clamp bytes available, obtain SG list position, map/unmap pages, advance positions, complete source or destination processing, skip bytes, copy to/from scatterwalks or SG lists, and fast-forward an SG list.

## Control Flow
Crypto code initializes a walk at an SG entry or offset, maps the current segment, processes a bounded number of bytes, unmaps and advances, then calls source or destination completion helpers. Copy helpers encapsulate common map/copy/unmap sequences.

## Dependencies
The header depends on crypto algorithm APIs, highmem mapping, memory management, and Linux scatterlist support.

## Integration Points
Hash, skcipher, AEAD, and compression code use scatterwalk to process user or kernel scatterlists without requiring linear buffers.

## Risks
Incorrect map/unmap pairing, cache flushing, or offset advancement can corrupt memory or lose data. Highmem and page boundary behavior must be correct on all architectures. Destination completion must flush dcache for written pages.

## Test and Build Signals
Signals include crypto tests with multi-entry scatterlists, highmem/page-boundary tests, in-place and out-of-place operations, copy helper tests, and KASAN/lockdep-clean execution.
