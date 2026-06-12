# Research: sources/linux/scripts/check-uapi.sh

## Purpose

`check-uapi.sh` checks whether changes to installed UAPI headers preserve backward ABI compatibility between two Git references or between a dirty tree and a past reference.

## Important APIs and Data Structures

- CLI options select base/past refs, parallel jobs, error log, ambiguity suppression, quiet mode, and verbosity.
- Exit codes distinguish success, ABI failure, and prerequisite failure.
- Key functions include `gen_suppressions()`, `get_file_list()`, `add_to_incompat_list()`, `do_compile()`, `install_headers()`, `check_uapi_files()`, `check_individual_file()`, `compare_abi()`, `check_deps()`, `run()`, and `main()`.
- Temporary state includes installed header trees, an incompatible-header grep list, an abidiff suppression file, per-header binaries, and per-header logs.

## Control Flow

`main()` parses options, redirects output in quiet mode, and calls `run()`. `run()` resolves refs, validates tools and Git ancestry, creates a temp directory, generates suppressions, installs headers for both refs with `make headers_install`, skips work if the installed header trees are identical, then checks each header that existed in the past ref. `check_uapi_files()` runs per-header checks in parallel up to `MAX_THREADS`.

For each header, `compare_abi()` compiles a tiny shared object including the old and new installed headers, runs `abidiff` with suppressions, ignores pure additions, writes detailed error logs for compile or ABI failures, and returns nonzero for incompatible changes.

## Dependencies

The script depends on Bash, Git, make, tar, find, grep, sed, sort, a C compiler, `abidiff` from libabigail, and optionally libdw compatibility when using Clang. It expects a kernel source tree with `usr/include/Makefile` and architecture-specific headers.

## Integration Points

It integrates with kernel review and CI workflows for UAPI stability. It uses `headers_install` as the source of public headers and libabigail as the ABI comparison engine.

## Risks

The script can inspect a dirty tree and archives other refs into temp directories; incorrect ref handling could compare unintended content. Suppressions intentionally ignore common safe enum and padding changes, so policy choices affect sensitivity. Header compilation is an approximation and excludes headers listed as incompatible with this method. Parallel background jobs require careful log collection.

## Test and Build Signals

Signals include prerequisite validation, successful `headers_install` for both refs, per-header compile success, `abidiff` exit zero or ignored additions, a final compatibility summary, and failure logs naming headers with ABI or compile issues.
