# Research: sources/gcc/zlib/examples/gzlog.c

## Purpose
`gzlog.c` implements an append-friendly gzip-backed log abstraction that keeps the on-disk `.gz` file valid after every operation while remaining recoverable across crashes. It batches short writes as stored blocks, compresses them once a threshold is reached, and coordinates recovery through a custom gzip extra field plus sidecar files.

## Important APIs/Data Structures
- Public API implementations declared by `gzlog.h`: `gzlog_open()`, `gzlog_write()`, `gzlog_compress()`, `gzlog_close()`.
- Internal `struct log` tracks file descriptor, base path, lock ownership, gzip extra-field state, compressed/total CRCs and lengths, and stored-block offsets.
- Static wire-format buffers:
  - `log_gzhead` for a gzip header with an `"ap"` extra subfield.
  - `log_gzext` for the 35-byte recoverable state record.
  - `log_gzbody` for an initially empty stored block and trailer.
- Operation constants: `NO_OP`, `APPEND_OP`, `COMPRESS_OP`, `REPLACE_OP`.
- Core internals:
  - locking/revalidation: `log_lock()`, `log_touch()`, `log_check()`, `log_unlock()`;
  - metadata I/O: `log_head()`, `log_mark()`, `log_last()`;
  - main operations: `log_append()`, `log_replace()`, `log_compress()`, `log_recover()`, `log_open()`, `log_close()`.

## Control Flow
- `gzlog_open()` allocates a `struct log`, builds the base path, then calls `log_open()`.
- `log_open()` obtains an exclusive `.lock`, opens/initializes `.gz` if needed, parses the gzip extra field with `log_head()`, and if an interrupted operation is recorded, calls `log_recover()` before returning a usable handle.
- `gzlog_write()`:
  - verifies the handle and lock ownership, reopening if needed;
  - writes the pending payload to `.add`;
  - marks the gzip extra field with `APPEND_OP`;
  - calls `log_append()` to extend the stored-block tail and rewrite the trailer;
  - triggers `gzlog_compress()` once the stored tail crosses the `TRIGGER` threshold.
- `gzlog_compress()` reads the uncompressed stored tail from `.gz`, writes it to `.add`, writes a future dictionary to `.temp`, marks `COMPRESS_OP`, then invokes `log_compress()`.
- `log_compress()` uses raw deflate plus optional dictionary priming from `.dict`, primes the bitstream using the old last-block tail, writes newly compressed bytes over the prior stored region, reconstructs the final empty stored block/trailer, marks `REPLACE_OP`, and finishes via `log_replace()`.
- `log_replace()` swaps `.temp` into `.dict`, deletes `.add`, and clears the extra-field op marker.
- `log_recover()` replays `APPEND_OP`, `COMPRESS_OP`, or `REPLACE_OP` using the extra field and any remaining `.add`/`.temp` files, while logging recovery actions to `.repairs`.

## Dependencies
- Public zlib APIs: `crc32()`, `deflateInit2()`, `deflateSetDictionary()`, `deflatePrime()`, `deflate()`, `deflateEnd()`.
- Public header [sources/gcc/zlib/examples/gzlog.h](/home/sansha-2/Github/learn_compiler/sources/gcc/zlib/examples/gzlog.h:1).
- POSIX APIs for file management, locking by lockfile convention, timestamps, rename/truncate/fsync semantics, and recovery sidecar files.

## Integration Points
- Exposes a small append-log API to external callers via `gzlog.h`.
- Depends on raw-deflate continuation features from zlib to splice compressed replacements back into the existing gzip member.
- Uses a gzip extra field as a durable state machine shared between the public methods and crash recovery.

## Risks
- Correctness depends on ordering guarantees between `fsync()`, extra-field rewrites, sidecar-file persistence, and lock ownership.
- The design assumes rewriting the extra field is effectively atomic at the storage level; if that assumption fails, recovery can be compromised.
- Multiple sidecar files (`.add`, `.dict`, `.temp`, `.lock`, `.repairs`) must stay coherent; operational environment issues like permissions or external deletion are explicitly part of the failure model.
- The lock is advisory via exclusive file creation plus staleness timeout, not kernel-enforced record locking.

## Test/Build Signals
- Exercises advanced raw-deflate APIs, dictionary priming, trailer rebuilding, and recovery-oriented file choreography.
- Successful use is a strong signal that low-level deflate continuation semantics remain stable.
- Recovery logic provides implicit durability tests across interrupted append/compress/replace phases.
