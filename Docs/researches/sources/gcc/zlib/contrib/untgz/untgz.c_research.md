# Research: sources/gcc/zlib/contrib/untgz/untgz.c

## Purpose
Implements a small utility that lists or extracts members from a gzip-compressed tar archive. It layers tar-header parsing, wildcard filtering, directory creation, and metadata restoration on top of zlib's `gz*` APIs.

## Important APIs/data structures
- `struct tar_header` and `union tar_buffer`: in-memory representation of 512-byte tar blocks.
- `struct attr_item`: linked list used to defer file-mode and timestamp restoration until extraction completes.
- Archive helpers: `TGZfname()`, `TGZnotfound()`, `getoct()`, `strtime()`, `setfiletime()`.
- Extraction helpers: `push_attr()`, `restore_attr()`, `ExprMatch()`, `makedir()`, `matchname()`.
- Core worker: `tar(gzFile in, int action, int arg, int argc, char **argv)`.
- CLI entry points: `help()` and `main()`.

## Control flow
- `main()` determines the program name, parses `-l` or `-h`, resolves the archive name by trying known tar/gzip suffixes, opens it with `gzopen()`, and dispatches to `tar()`.
- `tar()` reads fixed 512-byte blocks with `gzread()`. It alternates between header-processing mode and file-payload mode using `getheader` and `remaining`.
- When reading a header block, it parses mode, mtime, name, and typeflag. GNU long-name headers are handled by reading the following block into `fname` and setting `getheader = 2`.
- For directory entries it lists or creates directories and stores pending attributes.
- For regular files it optionally filters by wildcard arguments, creates parent directories on demand, opens the output file, and then streams subsequent payload blocks until `remaining` reaches zero.
- After each extracted file finishes, it closes the file and queues timestamp/mode restoration. At the end it restores all queued attributes and closes the gzip stream.

## Dependencies
- Uses `zlib.h` for `gzFile`, `gzopen()`, `gzread()`, `gzerror()`, `gzclose()`, and `zlibVersion()`.
- Standard C runtime for file I/O, strings, memory, and time conversion.
- Platform-dependent filesystem and timestamp APIs: POSIX `mkdir()/chmod()/utime()` or Windows shims plus `CreateFile()/SetFileTime()`.

## Integration points
- Built by `contrib/untgz/Makefile` and `Makefile.msc`.
- Demonstrates higher-level use of zlib's gzip file abstraction rather than raw Deflate APIs.
- Acts as a contrib example of combining zlib with another archive format parser.

## Risks
- Tar parsing is intentionally simple and only partially handles GNU extensions; unknown typeflags are mostly listed and skipped.
- `ExprMatch()` is a minimal wildcard matcher, not a full glob implementation.
- Extraction writes files directly relative to archive paths with only basic directory creation, so path-safety expectations are limited.
- Broken archives force `TGZ_INVALID` and abort, but structural validation is still lightweight compared with modern archive libraries.

## Test/build signals
- Build recipes exist for both Unix and Windows in the assigned subset.
- Runtime behavior can be manually validated with `-l` listing mode and selective extraction arguments, but no automated tests are provided here.
- The call to `zlibVersion()` in `help()` is a small integration signal confirming linkage against the expected zlib library.
