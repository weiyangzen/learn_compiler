# Research: sources/gcc/zlib/contrib/blast/blast.h

## Purpose
This header exposes the callback-based interface for the standalone PKWare DCL decompressor implemented in `blast.c`.

## Important APIs/Data Structures
- Callback types:
  - `typedef unsigned (*blast_in)(void *how, unsigned char **buf);`
  - `typedef int (*blast_out)(void *how, unsigned char *buf, unsigned len);`
- Main API:
  - `int blast(blast_in infun, void *inhow, blast_out outfun, void *outhow, unsigned *left, unsigned char **in);`
- Documents exact return codes: `2`, `1`, `0`, `-1`, `-2`, `-3`.

## Control Flow
The header describes the call contract rather than implementation flow. `blast()` optionally consumes caller-supplied initial input, requests additional buffers from `infun` only when needed, and emits output chunks of at most 4096 bytes through `outfun`. On return it may report any unread bytes back through `left` and `in`.

## Dependencies
- No external includes beyond standard C compilation context.
- Tied directly to `blast.c` semantics and buffer sizing.

## Integration Points
- Designed for embedding into applications that already manage their own input/output buffers or descriptors.
- Supports chaining into larger container parsers through the unused-input return path.
- The comments explicitly mention using the example program at the bottom of `blast.c` for command-line filtering.

## Risks
- The API exposes raw pointer/buffer contracts and requires callers to preserve buffer validity until the next callback or function return.
- The documented binary-mode requirement matters on platforms with text translation, so incorrect caller I/O mode can corrupt streams.
- Positive and negative error codes encode different failure classes, which callers must interpret correctly.

## Test/Build Signals
- The testable behavior is the success/failure contract described in the comments.
- Output chunk size is bounded (`len <= 4096`), which is an observable API guarantee for callback-based tests.
- The header's example reference aligns with the `TEST` build path in `blast.c`.
